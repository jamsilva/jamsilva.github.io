---
author: João Silva
pubDatetime: 2022-10-25T15:00:00Z
modDatetime: 2022-10-25T15:00:00Z
title: "Talks & Presentations"
slug: talks-and-presentations
featured: false
draft: false
tags:
  - talks
  - presentations
description: "Slides, speaker notes, and materials from technical talks and presentations."
---

This page collects slides, speaker notes, and accompanying materials from technical talks and internal presentations I have given over time—mostly focused on systems programming, Linux internals, observability, and low-level performance.

## 2022

### eBPF and friends *(October 2022)*
An introductory overview of the Linux eBPF architecture (VM, verifier, JIT, and maps), how it fits alongside `ftrace`, `perf_events`, and `bpftrace`, and why `libbpf`, BTF, and CO-RE solve the portability limitations of older BCC tooling. *(Sanitized version of an internal talk)*.

- [Annotated slides with speaker notes (PDF)](/talks-and-presentations/ebpf_intro_annotated.pdf)
- [Clean slides (PDF)](/talks-and-presentations/ebpf_intro.pdf)
- [LaTeX sources (tar.xz)](/talks-and-presentations/ebpf_intro.tar.xz)
