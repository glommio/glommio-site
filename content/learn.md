+++
title = "Learn"
description = "Tutorials, examples, and resources"
weight = 3
+++

# Learn Glommio

## Documentation

Official API documentation and guides.

[**docs.rs/glommio**](https://docs.rs/glommio/latest/glommio/)

Complete API reference with examples and detailed explanations.

## Introductory Article

A comprehensive introduction to Glommio's architecture and design philosophy.

[**Introducing Glommio**](https://www.datadoghq.com/blog/engineering/introducing-glommio/)

By DataDog - covers thread-per-core concepts, io_uring integration, and performance characteristics.

## Examples

Example code demonstrating Glommio's features.

[**GitHub Examples**](https://github.com/glommio/glommio/tree/main/examples)

Includes networking, file I/O, and task scheduling examples.

## API Reference

Complete API documentation.

[**docs.rs/glommio**](https://docs.rs/glommio/)

All public APIs with detailed documentation and usage examples.

## Community

Join the Glommio community for discussions, questions, and updates.

[**Zulip Chat**](https://glommio.zulipchat.com/)

Chat with other users and contributors.

## Requirements

Before getting started, ensure you have:

- **Linux kernel 5.8+** with io_uring support
- **Rust 1.65+** (minimum supported Rust version)
- **512 KiB locked memory** for io_uring

### Adjusting memlock limit

Glommio requires at least 512 KiB of locked memory for io_uring. Increase the `memlock` resource limit:

```bash
# Edit limits.conf
sudo vi /etc/security/limits.conf

# Add these lines:
*    hard    memlock        512
*    soft    memlock        512
```

Log out and back in for changes to take effect. Verify with:

```bash
ulimit -l
# Should output: 512
```

## Getting Help

- Check the [documentation](https://docs.rs/glommio/latest/glommio/)
- Search [GitHub Issues](https://github.com/glommio/glommio/issues)
- Ask in [Zulip Chat](https://glommio.zulipchat.com/)
