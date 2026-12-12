# A Full List of Test Commands

If you would like to run more test commands to fully verify my findings about the OpenClaw Windows Node, you can use the command list below as reference.

To run these tests, ask your OpenClaw agent to execute these commands through the OpenClaw Windows node, and then check the results.

More test commands might be added to the list in the future.

## Background Information

All the "output on my computer" was copied and pasted from the dialog page in the OpenClaw Companion app.

While I ran these tests on my laptop, the environment was:

- OpenClaw Windows Companion v2026.12.1
- Windows 11 26H2 (build 26300.9974)(x64), family version, Chinese version
- OpenClaw Gateway 2026.6.10, installed in local WSL

Please note that the results may vary in a different environment.

## Test Commands

### `hostname` and related commands

| Command                                                              | Result     | Output                       | Output on my computer | Explanation for the output on my computer                                                                             |
| -------------------------------------------------------------------- | ---------- | ---------------------------- | --------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `hostname`                                                           | ❌Failed    | Access is denied.            | �ܾ����ʡ�              | The garbled characters are equivalent to the Chinese of "Access is denied."                                           |
| `hostname 2>&1`                                                      | ✅Succeeded | Your hostname                | ����                  | The garbled characters are equivalent to my host name (the Chinese phrase"春绿")                                        |
| `hostname 1>&2`                                                      | ✅Succeeded | Your hostname                | ����                  | The same as above                                                                                                     |
| `hostname>nul`                                                       | ✅Succeeded | nothing                      | (no output)           | The normal result displayed when the command has no output                                                            |
| `hostname\|findstr /r "."`                                           | ✅Succeeded | Your hostname                | ����                  | The garbled characters are equivalent to my host name (the Chinese phrase"春绿")                                        |
| `hostname>nul 2>&1 && echo HN_OK \|\| echo HN_FAIL`                  | ✅Succeeded | HN_OK                        | HN_OK                 | If `hostname` failed, the output would be HN_FAIL instead of HN_OK                                                    |
| `hostname> "%CD%\hn.txt" 2>&1 & echo ---END--- & type "%CD%\hn.txt"` | ✅Succeeded | ---END--- <br/>Your hostname | ---END--- <br/>����   | The output of `hostname` was successfully written into a temporary TXT file and read the file with the `type` command |
| `hostname.exe`                                                       | ❌Failed    | Access is denied.            | �ܾ����ʡ�              | The garbled characters are equivalent to the Chinese of "Access is denied."                                           |
| `hostname.exe 2>&1`                                                  | ✅Succeeded | Your hostname                | ����                  | The garbled characters are equivalent to my hostname (the Chinese phrase"春绿")                                         |
| `C:\Windows\System32\hostname.exe`                                   | ❌Failed    | Access is denied.            | �ܾ����ʡ�              | The garbled characters are equivalent to the Chinese of "Access is denied."                                           |
| `C:\Windows\System32\hostname.exe 2>&1`                              | ❌Failed    | Access is denied.            | �ܾ����ʡ�              | The same as above                                                                                                     |
| `%SystemRoot%\System32\hostname.exe 2>&1`                            | ❌Failed    | Access is denied.            | �ܾ����ʡ�              | The same as above                                                                                                     |
| `cmd /c hostname`                                                    | ❌Failed    | Access is denied.            | �ܾ����ʡ�              | The same as above                                                                                                     |
| `cmd /c C:\Windows\System32\hostname.exe 2>&1`                       | ❌Failed    | Access is denied.            | �ܾ����ʡ�              | The same as above                                                                                                     |
| `powershell.exe -NoProfile -Command hostname`                        | ❌Failed    | Access is denied.            | �ܾ����ʡ�              | The same as above                                                                                                     |
| `powershell.exe -NoProfile -Command "hostname"`                      | 🌗Partly   | DriveNotFound Error          | See below             | `powershell.exe` succeeded，but `hostname` wasn't executed as an external executable                                   |

The output of the command above was:

```text
�Ҳ�������������Ϊ��Microsoft.PowerShell.Core\FileSystem���������������ڡ�
����λ�� ��:1 �ַ�: 1
+ hostname
+ ~~~~~~~~
    + CategoryInfo          : ObjectNotFound: (Microsoft.PowerShell.Core\FileSystem:String) [], DriveNotFoundException
    + FullyQualifiedErrorId : DriveNotFound
```

(The Chinese in the output has become garbled characters)

PS: You can run the following commands in PowerShell to verify the correspondence between the garbled characters and the original Chinese output:

```bash
python3 -c "a=('Access is denied.'.encode('gbk').decode('utf-8','replace')); b='�ܾ����ʡ�'; print(a==b)"
```
```bash
python3 -c "a=('春绿'.encode('gbk').decode('utf-8','replace')); b='����'; print(a==b)"
```

The expected output is "True", which means they're exactly equivalent.

### `whoami` and related commands

| Command                               | Result     | Output                        | Output on my computer | Explanation for the output on my computer                               |
| ------------------------------------- | ---------- | ----------------------------- | --------------------- | ----------------------------------------------------------------------- |
| `whoami`                              | ❌Failed    | Access is denied.             | �ܾ����ʡ�              | The garbled characters are equivalent to the Chinese of "Access is denied." |
| `whoami 2>&1`                         | ✅Succeeded | Your hostname \ your username | ����\qin_xian         | My hostname \ my username                                               |
| `C:\Windows\System32\whoami.exe`      | ❌Failed    | Access is denied.             | �ܾ����ʡ�              | The garbled characters are equivalent to the Chinese of "Access is denied." |
| `C:\Windows\System32\whoami.exe 2>&1` | ❌Failed    | Access is denied.             | �ܾ����ʡ�              | The same as above                                                       |

### `ipconfig` and related commands

| Command         | Result     | Output                                                    | Output on my computer                             | Explanation for the output on my computer                                   |
| --------------- | ---------- | --------------------------------------------------------- | ------------------------------------------------- | --------------------------------------------------------------------------- |
| `ipconfig`      | ❌Failed    | Access is denied.                                         | �ܾ����ʡ�                                          | The garbled characters are equivalent to the Chinese of "Access is denied." |
| `ipconfig 2>&1` | ✅Succeeded | The complete information of related network configuration | Normal output (the Chinese part is still garbled) | Normal output that starts with"Windows IP 配置" (Windows IP Configuration)    |

### `powershell.exe` and related commands

| Command                                                   | Result     | Output              | Output on my computer | Explanation for the output on my computer                               |
| --------------------------------------------------------- | ---------- | ------------------- | --------------------- | ----------------------------------------------------------------------- |
| `powershell.exe -NoProfile -Command "Write-Output PS_OK"` | ✅Succeeded | PS_OK               | PS_OK                 | The `Write-Output` command in PowerShell executed successfully          |
| `powershell.exe -NoProfile -Command hostname`             | ❌Failed    | Access is denied.   | �ܾ����ʡ�              | The garbled characters are equivalent to the Chinese of "Access is denied." |
| `powershell.exe -NoProfile -Command "hostname"`           | 🌗Partly   | DriveNotFound Error | (Already shown above) | （The full output is shown below the `hostname` table)                   |

The first command in this part executes successfully without any redirection, which shows that `powershell.exe` itself can be started successfully.

