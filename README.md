## Prerequisites

Ensure that Docker is installed, then run 'docker compose build' in the project directory.

## Running the application

Run the command 'python3 app.py [FILE]' - where [FILE] is the name of the source file (or path if not in local directory) that you wish to run the application against. The target file should only be either a C or C++ file.

## Purpose

The program has two functions: the static analyser and the fuzzer. The static analysis function will search through code to detect vulnerable functions, whereas the fuzzer will send exponentially larger and larger payloads to detect a memory corruption / buffer overflow vulnerability against the code. The goal of this program is to create a simple tool that can be easily used to perform static analysis and lightweight fuzzing against code files, specifically focusing on C/C++ code.

## Understanding Output

If any vulnerabilities are found, the exact details of this will be highlighted. The static analysis function will detail each vulnerable function that it has detected, including its specific location within the code. The fuzzing function will send a crash message as soon as a payload manages to successfully cause a buffer overflow. If there are no concerns, the application will state this clearly. 

## Additional Files

In order to validate the tool's effectiveness with ease, a range of vulnerable code files have been included in the subdirectory 'sample_code'. Each of the files within this directory showcases a vulnerability mapped to different CWEs. Additionally, the docker-compose file can be used for quick setup via the 'docker compose up' command.