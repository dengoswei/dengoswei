# Cheng Wei

I work on distributed systems, from replicated storage to infrastructure for training large language models.

## [PaxosStore](https://github.com/Tencent/paxosstore)

I’m one of the original authors and core maintainers of PaxosStore, a distributed storage system developed at WeChat. I helped launch the open-source project and worked on PaxosKV, its Paxos-based key-value store.

## Recent proposals

**[verl](https://github.com/verl-project/verl)** — I use verl for reinforcement learning and submit fixes upstream for issues I encounter in training runs. Two recent proposals address preventing unintended updates to the output layer during multi-token prediction and stopping multimodal rollouts from generating image or video placeholders without matching inputs.

**[torch_memory_saver](https://github.com/fzyzcjy/torch_memory_saver)** — I proposed reusing the first backup of frozen model weights across pause and resume cycles. This would avoid copying unchanged weights to CPU memory or disk on every pause. The proposal also covers direct disk I/O and compatibility with PyTorch’s expandable memory segments.
