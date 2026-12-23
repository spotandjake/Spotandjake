# About Me

Research Garden: https://spotandjake.github.io/quartz/

Hello, my name is Jake. I am a hobbyist compiler engineer currently working primarily on [Grain](https://grain-lang.org/). I've been interested in programming since I was young and grew up in the open-source community, working on a wide range of projects across different domains. I've always enjoyed exploring new areas of software engineering, taking ideas and experience from one domain and applying them to problems in another.

I initially got started with Python and JavaScript, doing web development and Discord bot work, but over the years I've explored everything from game development in C++ to backend and API development. In 2019, I became fascinated by compilers and programming language design after discovering Grain. I am now a core team member, maintaining and developing various parts of the language and its ecosystem, with a particular focus on compiler development, developer experience, and tooling.

Outside of Grain, I spend much of my time exploring compilers, WebAssembly, and development tooling. I'm particularly interested in WebAssembly's evolving ecosystem and the possibilities offered by features like WebAssembly GC and the Component Model. More broadly, I enjoy researching functional programming, type systems, and designing safe, expressive abstractions and languages while maintaining good performance.

## Grain

[Grain](https://grain-lang.org/) is one of my favourite projects to work on. I originally got involved as both a contributor and a user of the language. When I found that it was missing some basic math functions and documentation, I started contributing to fill those gaps and make the ecosystem better for everyone. Six years later, I'm still here, working alongside the rest of the team to maintain and push the language forward. It's been really rewarding to grow with the project and have the opportunity to help shape so many different parts of it.

Over the years, I've had the chance to work on a pretty broad range of things across Grain, from compiler and runtime development to the standard library and developer tooling. Some projects I've particularly enjoyed include rewriting Grain's `ToString` implementation, helping bring WebAssembly GC support to the language, developing its JSON module, and refactoring Graindoc into a more modular documentation system. I enjoy this kind of work because it gives me the opportunity to dig into how things fit together, improve the foundations, and make the language and its ecosystem better to work with.

## Brisk and Compilers

Beyond Grain, I've developed several compilers of varying complexity. Two of my more substantial projects are an optimizing compiler written for my third-year [AMOD-4901](https://github.com/spotandjake/amod-4901) reading course and [Brisk](https://github.com/spotandjake/Brisk), my own long-running programming language project.

The AMOD-4901 compiler grew well beyond the original scope of the course. Although the assignment was to build a basic static compiler for the Decaf language, I developed a multistage optimizing compiler largely from scratch. It supports features such as first-class functions and includes a small standard library with dynamic memory allocation. I also extended the original language specification and built out the compiler infrastructure to support a more cohesive language and more advanced features. I completed this work as an undergraduate in a graduate-level course.

Brisk is a more personal project, and the one that first sparked my interest in compiler development. I've been working on it since before I discovered Grain, primarily as a space to learn, experiment, and explore my own ideas about language design. Its current version, written in my final year of high school, implements a complete multipass compiler with higher-level language features and basic optimization passes. The compiler and supporting infrastructure are built almost entirely from scratch, with [Chevrotain](https://github.com/Chevrot/chevrotain) handling parsing.

Brisk has also led to some interesting work outside the compiler itself. I developed [BriskLinker](https://github.com/spotandjake/BriskLinker), a WebAssembly linker written entirely in Grain, designed to link arbitrary Wasm modules that follow Brisk's linking ABI. This gave me an opportunity to explore the lower-level details of WebAssembly modules and linking while building reusable tooling alongside the language.

Although active development has slowed, Brisk remains an ongoing project. Over the last few years, I've been designing a third major iteration focused on a more unified language, a more expressive type system with ideas around dependent types, and a simpler approach to incremental compilation and integrated build systems. I'm also developing the tooling and compiler infrastructure needed to build this version entirely in Grain. Much of the design work lives in the Brisk section of my [knowledge garden](https://spotandjake.github.io/quartz/Brisk/Brisk).

## WebAssembly

I was first introduced to WebAssembly through Grain, initially drawn to it as a compilation target for my own compiler projects. Over the last six years, that initial interest has grown into a much deeper appreciation for the technology and its ecosystem.

What excites me most about WebAssembly is its potential as a general-purpose compilation target. Its portability, sandboxing model, and relatively small execution interface make it an attractive foundation for software well beyond the browser. Developments like WebAssembly GC and the Component Model make that potential even more compelling, bringing better support for high-level languages and interoperability across language and runtime boundaries. I'm particularly passionate about seeing WebAssembly adopted more widely.

I've contributed to projects across the ecosystem, including [WABT](https://github.com/WebAssembly/wabt) and [Binaryen](https://github.com/WebAssembly/binaryen), and actively help maintain [Binaryen's OCaml bindings](https://github.com/grain-lang/binaryen.ml). My work spans tooling, API improvements, newer Wasm features, and language bindings, alongside integrating WebAssembly into my own compiler and language projects.

## Problem Solving

While I love working on compilers, I enjoy solving problems wherever they happen to arise. Working on Grain has taken me across a surprisingly broad range of languages, tools, and infrastructure, from OCaml, Reason, Rust, and C++ to JavaScript, TypeScript, Swift, and build systems. I've also spent considerable time debugging CI, build, and infrastructure issues, which has taught me to approach problems across multiple layers of a system rather than just the code immediately in front of me.

I also enjoy building things simply because they're interesting. That might mean experimenting with graphics, finding unusual ways to use HTML and CSS, or taking on deliberately impractical projects just to see if I can make them work.

## Engineering

Another interesting part of my background is that I started out in engineering. I was introduced to the world of metrology at a young age and grew up working across a variety of industries in quality control. Over the years, I have gained hands-on experience with a wide range of manufacturing technologies, from 3D printing and laser cutting to operating CNC machines and coordinate measuring machines (CMMs).

## Interests

- 🔭 I currently spend most of my time working on Grain and designing the next iteration of Brisk.
- 📫 How to reach me:
  - Discord: spotandjake
  - GitHub: Open an issue on my profile repository and I'll respond when I can.
- ⚡ Fun fact: Despite my love of compilers, I actually really enjoy high-level programming.

# Languages

## Languages I Like To Use

![Grain](https://img.shields.io/badge/-Grain-000)
![Reason](https://img.shields.io/badge/-Reason-000?logo=reason)
![OCaml](https://img.shields.io/badge/-OCaml-000?logo=ocaml)
![TypeScript](https://img.shields.io/badge/-TypeScript-000?logo=typescript)
![JavaScript](https://img.shields.io/badge/-JavaScript-000?logo=javascript)
![WebAssembly](https://img.shields.io/badge/-WebAssembly-000?logo=webassembly)
![HTML](https://img.shields.io/badge/-HTML-000?logo=html5)
![CSS](https://img.shields.io/badge/-CSS-000?logo=css&logoColor=663399)
![SCSS](https://img.shields.io/badge/-SCSS-000?logo=sass)

## Languages I Know (Comfortably)

![Grain](https://img.shields.io/badge/-Grain-000)
![OCaml](https://img.shields.io/badge/-OCaml-000?logo=ocaml)
![Reason](https://img.shields.io/badge/-Reason-000?logo=reason)
![TypeScript](https://img.shields.io/badge/-TypeScript-000?logo=typescript)
![JavaScript](https://img.shields.io/badge/-JavaScript-000?logo=javascript)
![WebAssembly](https://img.shields.io/badge/-WebAssembly-000?logo=webassembly)
![Python](https://img.shields.io/badge/-Python-000?logo=python)
![C#](https://img.shields.io/badge/-CSharp-000?logo=csharp)
![C](https://img.shields.io/badge/-C-000?logo=c)
![Go](https://img.shields.io/badge/-Go-000?logo=go)
![PHP](https://img.shields.io/badge/-PHP-000?logo=php)
![HTML](https://img.shields.io/badge/-HTML-000?logo=html5)
![CSS](https://img.shields.io/badge/-CSS-000?logo=css&logoColor=663399)
![SCSS](https://img.shields.io/badge/-SCSS-000?logo=sass)

## Languages I Have Written (Understand)

![C++](https://img.shields.io/badge/-C++-000?logo=cplusplus)
![Rust](https://img.shields.io/badge/-Rust-000?logo=rust)
![Swift](https://img.shields.io/badge/-Swift-000?logo=swift)
![SQL](https://img.shields.io/badge/-SQL-000)

# Stats

![Stats](./profile/stats.svg)

| [   ![  Grain  ](   ./profile/pin-grain.svg   )   ](   https://github.com/grain-lang/grain   ) | [   ![  Brisk  ](   ./profile/pin-brisk.svg   )   ](   https://github.com/Spotandjake/Brisk   ) |
|---|---|
| ![  Top Langs  ](   ./profile/top-langs.svg   ) | [   ![  If the Wakatime stats are not working check out my profile  ](   ./profile/wakatime.svg   )   ](   https://wakatime.com/@Spotandjake   ) |--------------------------------------------------------------------------------------------------|
