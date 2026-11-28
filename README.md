# FigCraft Android

Android packaging for Storytold FigCraft.

This repository contains the Android host for the upstream Rust/WebAssembly FigCraft application. The build downloads the upstream source, builds its existing web target, and packages that output into an Android WebView.

## Current target

- Android 8.0+ (API 26)
- Hardware-accelerated WebView
- Local packaged WASM/HTML assets
- Android file chooser integration
- Back navigation
- Release/debug APK builds through GitHub Actions

## Build architecture

FigCraft already has a browser target. The upstream project documents the web build with Trunk, and its web page is a full-screen canvas with touch scrolling disabled. This wrapper therefore avoids a premature Kotlin rewrite of the Rust editor.

The next Android-specific phase can replace the WebView host with a native Rust/egui Android surface if profiling shows that WebView performance or platform APIs are limiting.

## Build

GitHub Actions builds the current upstream storytold/figcraft source and uploads app-debug.apk.

## Upstream licensing

FigCraft is dual-licensed under MIT or Apache-2.0. The upstream repository's NOTICE and ATTRIBUTION.md remain the source of truth for third-party notices.
