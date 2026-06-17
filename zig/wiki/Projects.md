# Projects

This page catalogs the example projects and exercises from the "Introduction to Zig" book. Each project demonstrates practical application of Zig concepts.

## Summary

The book walks through several projects that progressively apply Zig's features: a Base64 encoder, a stack data structure, an HTTP server, and an image filter. Each project reinforces specific areas of the language.

## Explanation

### Base64 Encoder/Decoder

A streaming Base64 implementation using `std.io.Writer` pattern. Key concepts: [[Control-Flow|switch]] on char maps, [[Arrays-and-Slices|slice]] manipulation, [[Standard-Library|Writer]] interface, [[Testing]].

### Stack Data Structure

A generic [[Data-Structures|stack]] implementation using [[Comptime]] and [[Generics]]. Demonstrates slice-based backing storage, [[Allocators|allocator]] integration, and [[Defer-and-errdefer|defer]] cleanup patterns.

### HTTP Server

A minimal HTTP server using `std.net`. Demonstrates:
- TCP connection handling
- Request parsing and response formatting
- Threaded or single-threaded dispatch (see [[Threads]])
- Reader/Writer patterns for I/O (see [[Filesystem-and-IO]])

### Image Filter

A pixel-processing pipeline applying filters to images. Demonstrates:
- [[Vectors-and-SIMD]] for parallel pixel processing
- [[Arrays-and-Slices|Array]] manipulation for image data
- [[Comptime]] for filter kernel computation
- [[C-Interop]] for image format libraries (stb_image)

### Related Concepts

- [[Standard-Library]] — `std.net`, `std.fs`, `std.io`.
- [[Comptime]] — Generic data structures, compile-time computation.
- [[Testing]] — Test-driven project development.
- [[Build-System]] — Multi-file project structure.
