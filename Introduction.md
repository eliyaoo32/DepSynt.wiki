# Run on VS Code
Requires C/C++ and CMake extensions in VS Code.

I use the following configuration.

_tasks.json_
```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Build: Find Deps",
            "type": "shell",
            "command": "cmake --build ${workspaceFolder}/build --config Debug --target find_dependencies -- -j 4",
            "options": {
                "cwd": "${workspaceFolder}/build"
            },
            "group": {
                "kind": "build",
                "isDefault": true
            }
        }
    ]
}
```


_launch.json_
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Find Deps (ltl2dpa16)",
            "type": "cppdbg",
            "preLaunchTask": "Build: Find Deps",
            "request": "launch",
            "program": "${workspaceRoot}/build/find_dependencies",
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "environment": [],
            "externalConsole": false,
            "MIMode": "lldb",
            "args": [
                "--formula=((Fa & Fb & GFp0) | (FG!p0 & (G!a | G!b))) & G((p0 & !p1) | (!p0 & p1))",
                "--input=a,b,c",
                "--output=p0,p1",
                "--verbose",
                "--algorithm=automaton"
            ],
        }
    ]
}
```

clang-format configuration
```json
{
   BasedOnStyle: Google,
   IndentWidth: 4,
   ColumnLimit: 90
}
```