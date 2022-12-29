# Run on VS Code
Requires C/C++ and CMake extensions in VS Code.

Example of vscode configurations:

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
        },
        {
            "label": "Build: Synthesis Tool",
            "type": "shell",
            "command": "cmake --build ${workspaceFolder}/build --config Debug --target synthesis -- -j 4",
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
            "name": "Find Deps by Automaton (ltl2dpa16)",
            "type": "cppdbg",
            "preLaunchTask": "Build: Find Deps",
            "request": "launch",
            "program": "${workspaceRoot}/build/find_dependencies",
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}/src",
            "environment": [],
            "externalConsole": false,
            "MIMode": "lldb",
            "args": [
                "--formula=((Fa & Fb & GFp0) | (FG!p0 & (G!a | G!b))) & G((p0 & !p1) | (!p0 & p1))",
                "--input=a,b,c",
                "--output=p1,p0",
                "--verbose",
                "--algorithm=automaton"
            ],
        },
        {
            "name": "Find Deps by Formula (ltl2dpa16)",
            "type": "cppdbg",
            "preLaunchTask": "Build: Find Deps",
            "request": "launch",
            "program": "${workspaceRoot}/build/find_dependencies",
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}/src",
            "environment": [],
            "externalConsole": false,
            "MIMode": "lldb",
            "args": [
                "--formula=((Fa & Fb & GFp0) | (FG!p0 & (G!a | G!b))) & G((p0 & !p1) | (!p0 & p1))",
                "--input=a,b,c",
                "--output=p1,p0",
                "--verbose",
                "--algorithm=formula"
            ],
        },
        {
            "name": "Synthesis (ltl2dpa16)",
            "type": "cppdbg",
            "preLaunchTask": "Build: Synthesis Tool",
            "request": "launch",
            "program": "${workspaceRoot}/build/synthesis",
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}/src",
            "environment": [],
            "externalConsole": false,
            "MIMode": "lldb",
            "args": [
                "--formula=((Fa & Fb & GFp0) | (FG!p0 & (G!a | G!b))) & G((p0 & !p1) | (!p0 & p1))",
                "--input=a,b,c",
                "--output=p1,p0",
                "--verbose"
            ],
        },
        {
            "name": "Synthesis (03)",
            "type": "cppdbg",
            "preLaunchTask": "Build: Synthesis Tool",
            "request": "launch",
            "program": "${workspaceRoot}/build/synthesis",
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}/src",
            "environment": [],
            "externalConsole": false,
            "MIMode": "lldb",
            "args": [
                "--formula=G (! hburst_0 && ! hburst_1 -> single && (hburst_0 && ! hburst_1 -> burst4) && (! hburst_0 && hburst_1 -> incr) && ! (single && (burst4 || incr)) && ! (burst4 && incr))",
                "--input=hburst_0,hburst_1",
                "--output=incr,burst4,single",
                "--verbose"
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