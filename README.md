<a href="https://d4vidrg07.github.io"><img src="assets/banner.svg" width="100%" alt="I look for the path an attacker would take, and I close it. A map goes from Carol, at the help desk, to Administrator, and the first step is cut."></a>

# Hi, I'm David

I'm a second-year Computer Engineering student at ULPGC, in the Canary Islands. **I'm looking for an internship in cybersecurity or cloud security**, in the Netherlands, Spain or elsewhere in Europe, and I'm willing to relocate.

**[Try the interactive map on my website](https://d4vidrg07.github.io)** and stop Carol before she becomes administrator.

## Main project: iam-attack-paths

**Who in this AWS account could become administrator?** Several harmless permissions can add up to full control. This tool reads an export of the account, finds those paths and gives the smallest set of relations to cut.

<a href="https://d4vidrg07.github.io/demo/iam-attack-paths.html"><img src="assets/iam-attack-paths.png" width="100%" alt="Report of iam-attack-paths: a graph with the path from the user carol to Administrator, through bob and the role lambda-admin"></a>

- **Security:** ten privilege escalation techniques, each one with its fix and its reference.
- **Algorithms:** shortest paths with Dijkstra and a minimum cut, both written from scratch and compared with brute force in the tests.
- **Safe to run:** it works offline, without credentials or dependencies. When the data is not enough, it answers "uncertain" instead of guessing.

Python, 87 tests, developed with the help of AI. The code is not public yet: [open the example report](https://d4vidrg07.github.io/demo/iam-attack-paths.html).

## Now building: ssh-log-detector

Every server on the internet receives login attempts all day. Which ones are a real attack, and did any of them work? This Python tool will detect brute force, password spraying and user enumeration in SSH logs, mapped to MITRE ATT&CK. The tests are ready. The parser and the detectors come next, and I'm writing them myself.

## Code you can read today

| Repository | What it shows |
|---|---|
| [Algorithms and Programming](https://github.com/d4vidrg07/Algorithms-and-Programming) | Algorithm exercises in Python, tested automatically. I'm adding graphs, dynamic programming and branch and bound. |
| [MIPS Assembly](https://github.com/d4vidrg07/MIPS-Assembly) | Registers, memory and the stack, with every program checked in a simulator. |
| [Python](https://github.com/d4vidrg07/Python) | Linked lists from scratch, classes and regular expressions. |
| [Java](https://github.com/d4vidrg07/java-dsa) | Linked data structures and object-oriented programming. |

## How I work

- **I check my code.** Tests run on GitHub in these four repositories.
- **I write down what fails.** The bugs I know about are in the READMEs, not hidden.
- **I've used AI since ChatGPT came out**, when I was still at school. I learned to study and build with it, and I also learned that it can be wrong and sound sure. So I test what it gives me, and I say when I use it and what for.

**Learning now:** AWS IAM, Linux and network security. I'm at the beginning in security, and I learn by building.

**Would you like to talk?** [Leave me a message](https://github.com/d4vidrg07/d4vidrg07.github.io/issues/new).
