---
name: brainstorm
description: Use when asked to brainstorm a set number of options, some of them wacky or unconventional, before choosing one.
license: MPL-2.0
invocable: true
argument-hint: "[N options] [M wacky]"
---
<!--
Copyright (c) 2026 Joseph Hale
SPDX-License-Identifier: MPL-2.0
-->

# Brainstorm

State the requirement in one line. If you can't, ask and stop. Then generate
at least N options, at least M of them wacky, before settling on any. A
missing N is 20, and a missing M is a quarter of N. N counts every option,
ruled out or not, and is a floor: go past it when the space holds more.

- **Range wide.** Reach N by widening the frame, not by padding with variants
  of one approach. Include the operator's suggestion and your own first
  instinct, so they compete with the rest.
- **Make the wacky ones real.** Unconventional, but each one able to work. They
  are there to break the frame, so mark them.
- **Choose the smallest complete option**, the simplest one that fully meets
  the requirement, wacky or not. Show the whole list as a table, one line per
  option on what it misses or why it fits. Then say why the choice beats the
  runner-up.
- **Leave the call to the operator** unless told to proceed. Name the choice as
  the decision, with the runner-up as the alternative.
