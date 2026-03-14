# Coding Agents

## Claude Code

What Jeremy used to review the initial Claude Code PR:

```
lemonade-server.exe serve --ctx-size 128000 --port 11434 --llamacpp rocm --llamacpp-args="--no-mmap -b 16384 -ub 16384 -fa on" --log-level debug
ollama launch claude --model Qwen3-Coder-30B-A3B-Instruct-GGUF
```

## Qwen3.5 Presets

Some presets for Qwen3.5-35B-A3B with parameters recommended by [Unsloth](https://unsloth.ai/docs/models/qwen3.5#qwen3.5-35b-a3b)

[Qwen3.5-35B-A3B-NoThinking.json](https://github.com/user-attachments/files/25752875/Qwen3.5-35B-A3B-NoThinking.json)

[Qwen3.5-35B-A3B-ThinkingCoder.json](https://github.com/user-attachments/files/25752877/Qwen3.5-35B-A3B-ThinkingCoder.json)

[Qwen3.5-122B-A10B-NoThinking.json](https://github.com/user-attachments/files/25995922/Qwen3.5-122B-A10B-NoThinking.json)

[Qwen3.5-122B-A10B-ThinkingCoder.json](https://github.com/user-attachments/files/25995923/Qwen3.5-122B-A10B-ThinkingCoder.json)

Thinking preset for Qwen3.5-9B. Can be easily adapted to the other small version of Qwen3.5

[Qwen3.5-9B-Thinking.json](https://github.com/user-attachments/files/25788722/Qwen3.5-9B-Thinking.json)

> ***Note*** `ctx_size = 0` sets the context size to the model's preferred context size, 256K in this case.
