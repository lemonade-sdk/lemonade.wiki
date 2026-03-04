# Coding Agents

## Claude Code

What Jeremy used to review the initial Claude Code PR:

```
lemonade-server.exe serve un --ctx-size 128000 --port 11434 --llamacpp rocm --llamacpp-args="--no-mmap -b 16384 -ub 16384 -fa on" --log-level debug
ollama launch claude --model Qwen3-Coder-30B-A3B-Instruct-GGUF
```