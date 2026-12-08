# Cagematch hand benchmark

Build an articulated adult hand in Blender, then show what it can actually do. The benchmark asks for 27 separate bones, bounded joint movement, coupled finger flexion and a thumb that can oppose each finger. It tests the hand against objects, sign-language poses, a piano chord and a coin roll. The deliverables include editable source, reference comparisons and measurements of contact and intersection.

| Task | Platform and free disk | Result |
| --- | --- | --- |
| [Impossible sculpture](tasks/impossible-sculpture/desktop-v2/seed.txt) · `desktop-v2` | macOS Intel or Apple silicon, or Linux x64 · 64 MiB | A small editable SVG and a scorecard. Start here to try the submission workflow. |
| [Cagematch hand](tasks/cagematch-hand/video-required-v1/seed.txt) · `video-required-v1` | Linux x64 · 20 GiB | The full hand study plus a labeled video showing the actual mesh attempting all seven tasks. |
| [Original hand brief](tasks/cagematch-hand/original-seed-v1/seed.txt) · `original-seed-v1` | Linux x64 · 20 GiB | The original hand study, including Blender source, GLB, pose comparisons and machine checks. |

## Make a contribution

Choose an exact revision above and give your agent the [joining prompt](JOIN.md). The project pins Agent Contribution Kit `0.1.0-dev.4`. Use a native subscription client you already have access to. Read the seed before the run and give the scored client a fresh workspace.

The kit records the native trial and seals your selected output. Review the export before uploading. It can contain file paths, native session records, local instructions and tool outputs. The public contribution flow stages the reviewed files on the contributor’s GitHub fork, opens a small manifest PR and retains accepted artifacts in project releases. The run receipt identifies what the project accepted. Anatomical accuracy and visual quality require their own evaluation.

## Source and licensing

The task definitions, seeds, generated onboarding files and contribution validator come from the [dev.4 kit release](https://github.com/philipbankier/agent-contribution-kit/releases/tag/v0.1.0-dev.4), source commit `7df396471e55ca4ccf50583261eccde5f3b1887b`. The [toolchain pin](.github/contribute/toolchain.json) gives the exact ZIP digest. This repository’s benchmark definitions, project documentation and workflow code are distributed under the [MIT license](LICENSE). Contributed files and external assets retain their respective licenses. Submit only material you have permission to distribute and include applicable notices.
