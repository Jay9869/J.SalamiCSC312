# QUESTION ONE

- **src/interpreter.rs:329-342** inside Expr::Logical at **src/interpreter.rs:314-345**
- After evaluating left at **src/interpreter.rs:320**, TokenType::Or will check if left.is_truthy() from **src/interpreter.rs:330** and then returns Ok(left) from **src/interpreter.rs:331** without evaluating right, only after evaluating right at **src/interpreter.rs:333** is when left is falsey. TokenType::And checks if !left.is_truthy() (**src/interpreter.rs:337**) and returns Ok(left) (**src/interpreter.rs:338**) without evaluating right, only evaluating right at **src/interpreter.rs:340** when left is truthy
- For the nil or "fallback", nil.is_truthy() is false, so line 333 evaluates the right operand and then it will return "fallback". For 0 and 1, 0 is truthy in Kobo (section 2.1), so !left.is_truthy() at line 337 will be false, and line 340 evaluates and returns 1.
- Returning true/false instead would have still passed tests that only inspected truthiness (like if/while conditions or 1 + 1 == 2 and 2 \* 2 == 4 in **tests/phase-3/valid/logical.kobo**). Because of that, true/false have the same truthiness as the operand they replace but it would fail tests that print or use the actual operand value like print nil or "fallback";, print "first" or "second";, print 0 and 1;, print nil and 1;, and print false or nil; in **tests/phase-3/valid/logical.kobo**

# QUESTION TWO

- **lookup** is at **src/resolver.rs:173-198** and **end_scope** is at **src/compiler.rs:383-395**
- lookup walksthrough self.locals from the innermost to the outermost section at compile time (**src/resolver.rs:183**). It then records the locals stack slot index in Resolved::Local (**src/resolver.rs:191-194**). The compiler turns that directly into Op::GetLocal(slot) (**src/compiler.rs:222**) and then Op::SetLocal(slot) (**src/compiler.rs:245**), so the vm reads and writes self.stack[base + slot] (**src/vm.rs:124**, **src/vm.rs:140**) in O(1) time via the means of direct vector indexing. However, the tree walking interpreter stores scopes as a Vec<HashMap<String, Value>> and it still has to hash the name string on every read/write (env.get_at at **src/interpreter.rs:182**) and then allocate/drop a HashMap on every block (**src/interpreter.rs:96**, **src/interpreter.rs:106**)
- If end_scope emits one Pop too little at **src/compiler.rs:391-394**, a dead local value would be left on the vm stack when the block exits. Every local declared afterwards in the same frame lands one slot too high so Op::GetLocal/Op::SetLocal reads and overwrites the wrong slot (and loops will leak one value per iteration). **phase-4** (--vm) will catch this because it tests the stacks discipline and local slot reuse across the blocks and loops whereas **phase-3** does not. It runs on the tree walker (which pops a whole HashMap in env.pop_scope()), and even when run with --vm, its tests do not stress the post block slot reuse.

# QUESTION THREE

- Extension (string escape sequences \n, \t, \", \\) is implemented at **src/scanner.rs:203-212** inside fn string(), when self.peek() == '\\', it consumes the backslash and checks at_end() / \n before consuming the escaped character on line 213, so \" does not close the string early while self.add(Str) at **src/scanner.rs:226** still preserves the raw source lexeme for --tokens
- For the parser side, it is at **src/parser.rs:568-612** inside fn primary(). It slices off the quotes (let raw = &text[1..text.len() - 1];) and then translates \n, \t, \", and \\ into '\n', '\t', '"', and '\\' before constructing Value::Str(value) at **src/parser.rs:614**
- The back end (interpreter.rs, compiler.rs, vm.rs) had the feature for free with zero bytecode or vm changes because all of the escape processing happens in the front end (scanner.rs and parser.rs) before the AST is handed off. Both of the engines only ever see Expr::Literal { value: Value::Str(value), .. }, which already holds the unescaped String. The interpreter clones it at **src/interpreter.rs:171** then the compiler places it in the constant table with Op::Constant at **src/compiler.rs:204-205** and then the vm pushes it at **src/vm.rs:61-67**

- Before extension for the **scanner** sections commit hash - ac65e435224e8b20ad4e4727969838e50a6f9f51

- (src/scanner.rs:193-201), while self.peek() != '"' { ... string_holder.push(self.advance()); } (no backslash check, so \" ended the string early)

- After extension fix for the **scanner** sections commit hash - 577b729825e3692aa7c3acf6c228ed1489fd80c1
- (src/scanner.rs:203-212), if self.peek() == '\\' { string_holder.push(self.advance()); ... }

- Before the extension for the **parser** sections commit hash - b828a566772df5f66f91b7e809414d5cc60e73bb
- (src/parser.rs:567), let value = text[1..text.len() - 1].to_string();

- After extension fix for the **parser** sections commit hash - 25a2e59c2cccffe55c3c141b358c66f4b5b4aa34
- (src/parser.rs:568-595), let raw = &text[1..text.len() - 1]; ... match chars.next() { Some('n') => { value.push('\n'); } ... }
