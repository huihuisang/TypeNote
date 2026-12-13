# TypeNote Agent Guide

## Project Scope

TypeNote is the macOS keyboard sound app. See [README](README.md) for setup, SoundFont inputs, and the project map.

## Required Constraints

- Keep real team settings in the local configuration. Use the existing template for setup changes.
- Keep app changes separate from the screenshot generator and release pipeline.

## Verification

- Build the `TypeNote` scheme in `TypeNote.xcodeproj` for app changes. Select affected checks from the Xcode project and package.

## Read for This Task

- Local setup or SoundFont changes → README.
- Screenshot generator changes → [scoped instructions](screenshots-generator/AGENTS.md).
- Release or update feed changes → inspect `release.sh` and the current appcast before acting.

## Git 分支与推送 / Git branches and pushes

- 日常开发默认在 `dev`；开始前核对当前分支及远端状态。用 Jujutsu 时，使用 `dev` 书签及该项目既有的 JJ 同步流程。
- 日常改动通过项目要求的检查后，仅提交本任务范围内的文件，默认推送到项目自有远端的 `dev`，无需逐次确认；不推其他人的改动、不强推。
- `main`（尚用 `master` 的项目则为 `master`）是正式发布分支。到正式打包或发布时，才由用户决定是否将对应版本合入并推送；打包请求本身不等于推送、部署或发布授权。保留现有 CI、签名、发布和上游边界。
