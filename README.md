# howtf.io examples

Reproducers and tools that go with the posts on [howtf.io](https://howtf.io).
Each folder has its own README with build and run steps.

| Folder | Post |
| --- | --- |
| [`demo/elf-linking`](demo/elf-linking) | [howtf does ./app reach main()?](https://howtf.io/blog/ELF-Linking-101/) |
| [`demo/rdma-symbol-collision`](demo/rdma-symbol-collision) | [howtf can a device be both present and not found?](https://howtf.io/blog/split-state-linking/) |
| [`tools/symsplit`](tools/symsplit) | [howtf can a device be both present and not found?](https://howtf.io/blog/split-state-linking/) (scanner) |
| [`demo/rdma-fork-dontfork`](demo/rdma-fork-dontfork) | [howtf did a four-byte buffer crash the checkpoint worker?](https://howtf.io/blog/four-bytes-one-page/) |
| [`demo/nccl-teardown-fin`](demo/nccl-teardown-fin) | [howtf did the training job hang after the training was done?](https://howtf.io/blog/close-is-not-a-message/) |
| [`demo/clock-signed-slew`](demo/clock-signed-slew) | [howtf did the clock just keep slowing down?](https://howtf.io/blog/asking-the-clock-to-slow-down/) |

MIT licensed, see [LICENSE](LICENSE).
