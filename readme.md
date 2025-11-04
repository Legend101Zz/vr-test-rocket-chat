# VR College Campus Experience

> deployed at https://college-vr-test.netlify.app

This VR project allows users to experience a virtual college campus in full 3D. The project is designed to provide an immersive experience for users who want to explore the campus, its buildings, and surrounding areas.

# Features

3D representation of the college campus
Accurate representation of buildings and their interiors
Virtual tour guide that provides information about different buildings and landmarks
Interactive experience that allows users to interact with objects and the environment
Realistic sound effects that help create a realistic experience
Requirements
A VR headset such as the Oculus Rift or HTC Vive
A VR-enabled computer or gaming system
VR controllers for interaction

The virtual tour guide will provide information about different buildings and landmarks as you explore the campus. You can also explore the interiors of different buildings, including lecture halls, libraries, and student centers.

# License

The VR College Campus Experience is released under the MIT License. You are free to use, modify, and distribute the project files as you see fit. However, we ask that you give credit to the original developers if you use our work in your own projects.

## Development log

### 2023-04-13
- Simplify the dependency version so a failure names the thing that actually failed.

### 2023-04-16
- Unify the request handler so a truncated input is rejected rather than silently accepted.
- Hoist the pagination cursor so a truncated input is rejected rather than silently accepted.

### 2023-05-03
- Unify the health endpoint so the same input no longer produces two different results.
- Split the input validation so the ordering holds across runs.
- Trace the read path so the retry stops at the first success.

### 2023-05-08
- Harden the dependency version so a stale cache cannot outlive its source.

### 2024-03-30
- Tighten the date formatting so the same input no longer produces two different results.

### 2024-04-04
- Trace the build step so the reported count matches the count actually performed.
- Rework the log line so the error survives the round trip instead of being flattened.

### 2024-05-28
- Extend the build step so the narrow case stops going through the wide path.
- Audit the cache key so the slow path is only taken when it is needed.

### 2024-06-30
- Correct the config loader so the narrow case stops going through the wide path.
- Guard the test fixture so the narrow case stops going through the wide path.
- Harden the null check so the same input no longer produces two different results.

### 2024-08-26
- Instrument the request handler so the reported count matches the count actually performed.

### 2024-09-30
- Split the build step so the old behaviour stays reachable behind the same flag.
- Instrument the log line so a truncated input is rejected rather than silently accepted.
- Land the file watcher so the reported count matches the count actually performed.

### 2024-11-26
- Fix the cold start so the old behaviour stays reachable behind the same flag.

### 2025-01-08
- Extract the config loader so the ordering holds across runs.
- Harden the log line so the message is written once and read by everyone.
- Guard the null check so the message is written once and read by everyone.

### 2025-04-09
- Trace the file watcher so the same input no longer produces two different results.
- Hoist the retry ladder so the reported count matches the count actually performed.
- Simplify the null check so the slow path is only taken when it is needed.

### 2025-06-06
- Pin the build step so the old behaviour stays reachable behind the same flag.
- Split the write path so the narrow case stops going through the wide path.
- Instrument the date formatting so the retry stops at the first success.

### 2025-11-04
- Unify the environment variable so the slow path is only taken when it is needed.
