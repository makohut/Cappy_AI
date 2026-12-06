# Cappy

Cappy is a terminal assistant for a folder you choose. It uses a locally served
GPT-OSS 20B model with reasoning set to high. It can answer questions, list
folders, read UTF-8 files, and propose creating, replacing, or deleting text
files up to 64 KiB. Chat history stays in memory for the session.

## Run on Linux

1. Install and start [Ollama](https://docs.ollama.com/linux).
2. Download the [GPT-OSS 20B model](https://ollama.com/library/gpt-oss), which
   requires about 14 GB of disk space.

   ```sh
   ollama pull gpt-oss:20b
   ```

3. From the repository directory, pass the folder Cappy should work in.

   ```sh
   python3 cappy.py /path/to/project
   ```

Type `/exit` to quit.

## File changes

Cappy displays the destination and the proposed diff for every change. Type
`yes` at the approval prompt to apply that change. Any other response denies
it. Multi-file requests require a separate approval for each changed file.
Choose a dedicated project folder so its contents can be read on demand.
Cappy uses the local Ollama endpoint and exposes only its four filesystem tools.
Run it in a workspace you control, since concurrent external writes can race
with file operations.
