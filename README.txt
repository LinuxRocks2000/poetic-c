# Poetic C

This is my quirky lil C dialect designed primarily to learn LLVM.

It is partially inspired by Haskell and Rust. And a little bit of Lisp and JavaScript. And of course, C.

Being LLVM it can run on any platform, but the primary target is Linux.

One of my major goals is interoperability with Rust and C; I want to be able to write useful libraries for my useless toy, after all!

Another major goal is being powerful enough to bootstrap the compiler and interpreter.

At the moment, the only implementation is in Rust.


Poetic C intends to strike a balance between the elegance of Rust and the insanity of "C but functional". This is the hello, world program:

```
import std::*;

cfun nolt typed main(i32 argc, **byte argv) {
	print("hello, world!");
}
```

the print function itself can be defined in terms of library calls:

```
import linux;
import std;

fn print(msg) algorithm msg.to_cstring() -> linux::std_output -> std::create_file_from_fd -> linux::file_write;

cfun nolt typed returns i32 main(i32 argc, **byte argv) {
	print("hello, world!");
	0
}
```

if you aren't already horrified you probably shouldn't be allowed on the internet.

the "cfun nolt typed" declaration literally just means "act normally" - functions in Poetic C are weird in a *lot* of ways.
Let's break it down.
* cfun: use the C calling convention.
* nolt: don't enable lifetimes - all memory must be manually handled (this is actually not terribly magical; it just prevents the compiler from complaining about the indeterminate lifetime of **byte argv)
* typed: don't enable generic parameters or return values.
* returns i32: forces the compiler to ignore its decisions about the return value and just return i32, complaining if it can't perform a safe elided cast (most things cannot) to i32 from whatever return value.

every function is generic by default: the types of both the parameters and the return value are elided and determined by the compiler.

The really scary part is the "algorithm" line. in Poetic C, "algorithm" basically allows you to destructure a sequence of statements or expressions and emulate soem elements of Haskell-like currying.
algorithms have an "imaginary stack", where the return values of every *term* are pushed. when a *term* is a callable function, as many arguments as necessary are popped off the imaginary stack and used as parameters.
If there aren't enough parameters on the imaginary stack, the compiler will throw an error.

Obviously then this line pushes pushes msg.to_cstring() which presumably is a NULL-terminated *byte, then std_output (the integer 0) to the imaginary stack, invokes create_file_from_fd to get a stream-like object,
then invokes linux::file_write on both of them. Or, expanded,

```
var file = std::create_file_from_fd(linux::std_output);
file.write(msg.to_cstring());
```
wait, what?
why?

this plays into the type system: beyond fundamental types, *there isn't one*.
instead, create_file_from_fd creates an *anonymous structure* like
```
struct {
	i32 fd,
	fn(_, *byte) write
}
```
and sets `write = linux::file_write`.

you should be scared.

this is a lot nicer in Poetic C thanks to type elision:

```
fn create_file_from_fd(i32 fd) {
	var rt;
	rt.fd := fd;
	rt.write := linux::file_write;
	rt
}
```

note that this is not a function reference: it is an associated function. the compiler can handle virtual function pointers, but prefers to associate them with the type; the anonymous type
returned by create_file_from_fd is only 4 bytes wide as opposed to 12.

this kind of type munging is probably not healthy.

note that the operator is `:=` not `=`: `=` assigns to a value in an object, while `:=` *modifies the type to make the assignment valid*. It is a best practice to use `=` as much as possible so it's clear
when you're modifying a type.

notably, this works with conditional branching as long as all branches produce the same final type.

hence the rule: ## types are defined by their contents ##.
Types are defined by their contents.
**** TYPES ARE DEFINED BY THEIR CONTENTS ****

this is kind of important.


Poetic C does not pretend to handle types well: its only concern is that it handles them beautifully.

We haven't seen any really generic arguments so far. Let's try one out:

```
import std::*;

fn generic(obj) {
	print("Hello, ");
	print(obj.to_string());
}

cfun nolt typed returns i32 main(i32 argc, **byte argv) {
	var obj;
	obj.name := "hello, world!";
	generic(obj);
	obj.name := 69;
	generic(obj);
}
```

This prints out exactly what you would expect:
Hello,
hello, world!
Hello,
69

why would you expect this? are you some kind of monster?

Because i32 (the default integer type if no other constraints exist) contains a builtin to_string() function, the second part is valid; because []byte no-ops on .to_string(), the first is valid.

(the difference between []byte and *byte is that []byte has length information inserted at the start, like a Pascal string)


Note that this means there are two different functions generated: generic(struct { []byte name } obj) and generic(struct { i32 name } obj).

I'm going to hell.


Poetic C doesn't presently support lifetimes because I don't know how I'm going to implement them. This means `nolt` is a no-op. I will be changing this behavior in the future.


Poetic C does not support variable arguments and never will. Instead: macros. Like rust!

```
macro print(instream, outstream) algorithm instream
	-> macro::arg_list // run the builtin arg_list parser, which parses a list of arguments from symbols and returns an array of struct { type arg_type, []byte name } (note: this will change as I think of new things to do with args)
		// type is a weird internal-ish representation of a Poetic C type
	-> outstream.write("using std{using linux{var out=std::create_file_from_fd(linux::std_output);")
	... r { outstream.write("out.write("); outstream.write(r); outstream.write(".to_string());") }
	-> outstream.write("}}");
```

Note the use of `using ... { }`, which essentially allows you to contain an import to a single block.
Note also the use of ... r instead of -> at one line in the algorithm: this unpacks a list (or a tuple) on the imaginary stack and executes the following statement for every value.
Finally, this doesn't actually provide newline support- it is not the real definition, so don't worry.




worry.



Poetic C supports sized arrays with []type and raw pointers with *type. Poetic C does not have mutability limits. Poetic C mostly sticks to the C calling convention.

Sometimes you'll want to give a builtin type new capabilities, like
```
var number = 3;
number.print_base2 = print_base_2;
```
This is not valid. Builtin types remain pure and have their own specific operations built in.

If you really, really want to do this, use the _deref function:

```
var number
number.number = 32
number._deref = |number| {
	&number.number
};

number.print_base2 = print_base_2;

// you can now use number like an i32 and also call print_base_2
```

This functionality is so often desired that you can actually call `.wrap()` to get an object from any basic type.

The closure there is nothing special - because it doesn't capture anything from its environment, it's just a function.
Poetic C does support closures that capture, which it detects automatically: in these cases, you don't get a fnrename (a compile-time function pointer, essentially) or a function pointer; you get an object
that contains all of the data it closes over and a special _call method that actually calls it. Any object with _call is callable.



Poetic C supports a built-in idea of state machines! This is essentially a generalized version of rust async and can be used the same way. For example:

Note that pollable comes after the function definition, because it is a property of the block rather than of the function signature.

```
fn state_machine pollable {
	print("hello, world");
	statebreak;
	32
}
```

Calling this returns an object with a state and local variables set up. That object is not _call() (to avoid confusion with higher-order functions) but has a .poll() function
that returns either :none or an :complete(i32) (32 in this case).

(note: there are no enums in Poetic C; instead, there are *labels* like in Elixir.)
(if a function returns labels, it cannot return data, but it can return any label: they will be aggregated like a tagged enum)
(labels can be matched)

Executing it looks like this:

```
cfun nolt typed returns i32 main(i32 argc, **byte argv) {
	var state = state_machine();
	algorithm state.poll() ->
		:none rewind ->
		:complete(r) print("Yielded number: r");
	0
}
```

This prints out "hello, world" and then "Yielded number: 32".
Insane, right?

This is another use we haven't seen of algorithms: they can match against labels. Statements in an algorithm that start with a label will only be executed if the label is matched by the highest thing
on the imaginary stack (which will be popped off); otherwise, it will proceed to the next statement.

Also, there is a reserved word `rewind` that restarts the algorithm, but that's not nearly as surprising.

`statebreak` simply forces the state machine to break at that point. It is only useful if you're trying to break up potentially expensive calls. You can invoke it anywhere, including in
loop bodies, to keep chunky functions from breaking application performance.


