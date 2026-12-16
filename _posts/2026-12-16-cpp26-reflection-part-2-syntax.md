---
layout: post
title: "C++26 Reflection: The Basic Syntax"
date: 2026-12-16
category: dev
tags: [cpp, cpp26, reflection, syntax]
excerpt_separator: <!--more-->
---
[Last week, we had a quick intro to C++26's probably most important feature: reflection](https://www.sandordargo.com/blog/2026/12/09/cpp26-reflection-part-1-intro). We saw that reflection in general is both about introspection and code injection. C++26 offers both, maybe with a bit more emphasis on introspection. Which makes sense if you think about it, as it's often the basis of meaningful code generation, an extension point for upcoming standards.

<!--more-->

We also saw that C++ reflection is compile-time, meaning that it has no runtime performance overhead unlike in some other languages. The compile-time nature of C++ reflection has some consequences on the syntax as well. So without further ado, let's jump into some practical details.

## How to compile reflection examples?

At the moment of writing this series (late 2026), you have proper production support of GCC (16.1 and above). Just don't forget to pass `-freflection` to the compiler. On Compiler Explorer, in addition to GCC we can also use:
- x86-64 clang (reflection)
- EDG (experimental reflection)

## How to enter the reflection world?

First, what is the reflection world? We are in the reflection world when we introspect code or manipulate the data that we get from introspection. Then there is the C++ world, the usual C++ we write every day. (I'm borrowing these terms from [Inbal Levi's talk at ACCU 2024](https://www.youtube.com/watch?v=G4i45R7sX8I))

So how do we enter the reflection world?

You can ask the compiler to give you the reflection value of an entity (a type, a variable, a function, a namespace, etc.) with the help of the reflection operator: prefix `^^`, e.g. `auto reflection_value = ^^MyType;`

I know what you think, `^^` looks horrible, right? And it's just the first element of the syntax of this whole new (sub)language. Why can't it be `^`, I've heard people ask. There are two main reasons. A single caret (`^`) is ambiguous with an operator in Objective-C. Besides, in C++ `^` is the binary XOR operator and it's better to have a clear distinction.

> What the reflection operator would be wasn't set in stone until about the end of the standardisation process. You'll find still relevant conference videos about reflection where a single `^` is used.

Let's see some code!

```cpp
// https://godbolt.org/z/GTP3z7Pz3
struct MyStruct {
    int num;
    bool flag;
};

int main() {
    [[maybe_unused]] constexpr auto reflection_value = ^^MyStruct;
}
```

## How to leave the reflection world?

We can leave the reflection world with the help of a *splicer* using the syntax of `[: reflection_value :]`. The easiest way to demonstrate this is by using the reflection operator and the splicer hand in hand.

```cpp
// https://godbolt.org/z/aTnqhG9q5
struct MyStruct {
    int num;
    bool flag;
};

int main() {
    [[maybe_unused]] typename[:^^MyStruct:] instance_of_my_struct{.num = 42, .flag = true};
}
```

Of course, this code doesn't make much sense, it's for demonstration purposes.

Note the `typename` keyword. We use it here to tell the compiler that the entity represented by the splice should be interpreted as a type.

> The `typename` prefix can be omitted in the same contexts as with dependent qualified names (i.e., in what the standard calls *type-only* contexts). For example:
>```cpp
>using MyType = [:sizeof(int)<sizeof(long)? ^^long : ^^int:];  // No explicit "typename" prefix
>```

Wouldn't it be better to use a variable `reflection_value` in our example?

It's certainly possible, but there is one thing to remember!

```cpp
auto reflection_value = ^^MyStruct; 
// error: consteval-only variable 'reflection_value' not declared 'constexpr' used outside a constant-evaluated context
[[maybe_unused]] typename [: reflection_value :] instance_of_my_struct{.num = 42, .flag = true};
```

This doesn't compile. `std::meta::info` is a consteval-only type, so a variable holding a reflection must be `constexpr` (unless we're inside a `consteval` function). On top of that, a splicer needs a constant expression anyway.

Remember, C++ offers compile-time (a.k.a. static) reflection, so reflections only exist during compilation. Let's add the missing `constexpr`:

```cpp
// https://godbolt.org/z/3n39xYbPa

struct MyStruct {
    int num;
    bool flag;
};

int main() {
    constexpr auto reflection_value = ^^MyStruct;
    [[maybe_unused]] typename [: reflection_value :] instance_of_my_struct{.num = 42, .flag = true};
}
```

## What is between the reflection operator and the splicer?

So far, we only used `auto` to represent what comes out of a reflection operator and goes into a splicer.

Here, `auto` stands for `std::meta::info`. Like everything else we need for working in the reflection world, it lives in `namespace std::meta` and the `<meta>` header. Depending on the compiler, you might find it in `<experimental/meta>` instead.

You might wonder why there's a single opaque type rather than separate types like `std::meta::variable`, `std::meta::type`, etc. There are good reasons for that choice.

## Conclusion

This week, we started to learn about the basics of C++ reflection syntax. We learned that we can enter the reflection world with the `^^` operator and leave it with the help of splicers (`[: reflection_value :]`).

We also briefly looked into what is between the two, `std::meta::info` being a single opaque type representing reflection information. These two become really powerful once we combine them with compile-time loops (`template for`) later in this series. But first, next week we'll dig deeper into `std::meta::info` and how to work with it.

{% include connect-deeper.html %}
