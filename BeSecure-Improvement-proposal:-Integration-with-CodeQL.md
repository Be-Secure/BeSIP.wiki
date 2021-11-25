| Study of CodeQL    |                       |                           |                                                                          |                                                                          |
| ------------------ | --------------------- | ------------------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
|                    | Different CodeQL form |                           |                                                                          |                                                                          |
|                    |                       | CLI form                  |                                                                          |                                                                          |
|                    |                       |                           | How one can set up the CLI                                               |                                                                          |
|                    |                       |                           |                                                                          | How to install application                                               |
|                    |                       |                           |                                                                          | How to configure                                                         |
|                    |                       | VScode \[as plugin\]      |                                                                          |                                                                          |
|                    |                       |                           | How one set up codeql as plugin                                          | How one set up codeql as plugin                                          |
|                    |                       | CI-CD (CLI + CI/CD tools) |                                                                          |                                                                          |
|                    |                       |                           | How one set up codeql in Continuous integration and delivery/deployment. | How one set up codeql in Continuous integration and delivery/deployment. |
| BeSman integration | Different CodeQL form |                           |                                                                          |                                                                          |
|                    |                       | CLI form                  |                                                                          |                                                                          |
|                    |                       |                           | Integrate VSCode tool while setting up BeSman environment.               | status: done                                                             |
|                    |                       |                           | Perform command line install of CodeQL plugin                            | status: hold                                                             |
|                    |                       | Plugin                    | Download and install CodeQL and related repos.                           | status: done                                                             |
|                    |                       |                           | Create ansible playbook for above activity.                              | status: done                                                             |
|                    |                       |                           | Integrate the same with bes tool                                         | status: ongoing                                                          |
|                    |                       |                           | Testing and release                                                      |                                                                          |
|                    |                       | CI-CD                     | script for setting up codeql tool set up in sever                        | status: done                                                             |
|                    |                       |                           | \[general\] packing other tools for CI CD                                | status: ongoing                                                          |

#### 1 .  Study of CodeQL

* How do one use CodeQL
  
## CLI form
    1. Currently Supported language.
| Language              | Identifier   |
| --------------------- | ------------ |
| C/C++                 | `cpp`        |
| C#                    | `csharp`     |
| Go                    | `go`         |
| Java                  | `java`       |
| JavaScript/TypeScript | `javascript` |
| Python                | `python`     |
| Ruby                  | `ruby`       |

## How one can set up the application 
<p>
### How to install application 
</p>

 1. Download the CodeQL CLI zip package
```
    https://github.com/github/codeql-cli-binaries/releases/download/v2.7.1/codeql-linux64.zip
```
2. Install zip tool and unzip the binary.

3. Run codeql binary 

```
 ./codeql
```
below output will confirm the installation of codeql
```
Usage: codeql <command> <argument>...
Create and query CodeQL databases, or work with the QL language.

GitHub makes this program freely available for the analysis of open-source software and certain other uses, but it is not itself free software. Type codeql
--license to see the license terms.

      --license              Show the license terms for the CodeQL toolchain.
Common options:
  -h, --help                 Show this help text.
  -v, --verbose              Incrementally increase the number of progress messages printed.
  -q, --quiet                Incrementally decrease the number of progress messages printed.
Some advanced options have been hidden; try --help -v for a fuller view.
Commands:
  query     Compile and execute QL code.
  bqrs      Get information from .bqrs files.
  database  Create, analyze and process CodeQL databases.
  dataset   [Plumbing] Work with raw QL datasets.
  test      Execute QL unit tests.
  resolve   [Deep plumbing] Helper commands to resolve disk locations etc.
  execute   [Deep plumbing] Low-level commands that need special JVM options.
  version   Show the version of the CodeQL toolchain.
  generate  Commands that generate useful output.
  github    Commands useful for interacting with the GitHub API through CodeQL.
  pack      [Experimental] Commands to manage QL packages.

```
4. Create a new CodeQL directory

5. Clone codeql-repo<br>
	https://github.com/github/codeql

7. Verify the CodeQL CLI setup

```
vagrant@node1:~/codeql_home/codeql$ ./codeql resolve languages


javascript (/home/vagrant/codeql_home/codeql/javascript)
csharp (/home/vagrant/codeql_home/codeql/csharp)
python (/home/vagrant/codeql_home/codeql/python)
html (/home/vagrant/codeql_home/codeql/html)
go (/home/vagrant/codeql_home/codeql/go)
cpp (/home/vagrant/codeql_home/codeql/cpp)
xml (/home/vagrant/codeql_home/codeql/xml)
csv (/home/vagrant/codeql_home/codeql/csv)
properties (/home/vagrant/codeql_home/codeql/properties)
java (/home/vagrant/codeql_home/codeql/java)
ruby (/home/vagrant/codeql_home/codeql/ruby)

```
Refer the link for more details
[Getting started with CodeQL](https://codeql.github.com/docs/codeql-cli/getting-started-with-the-codeql-cli/)

### How to configure

For scanning the code base, CodeQL database is requried, 

CodeQL analysis relies on extracting relational data from the code to be scanned. CodeQL databases contain all of the important information about a codebase, which can be analyzed by executing CodeQL queries against it. 

Run below command for creating database
```
codeql database create <database> --language=<language-identifier>

```
`<database>`: a path to the new database to be created. This directory will be created when you execute the command—you cannot specify an existing directory.

`--language`: the identifier for the language to create a database for

Refer the link for more details
[Configure CodeQL](https://codeql.github.com/docs/codeql-cli/creating-codeql-databases/)

## VScode form

1. Install VS code
2. Install plugin, CodeQL
3. Place the code to be scanned and queries in the specified areas which will be appear while clicking the plugin icon.

Please refer below link for extended reading.
[CodeQL for Visual Studio Code : more info](https://codeql.github.com/docs/codeql-for-visual-studio-code/setting-up-codeql-in-visual-studio-code/)

## CI-CD  set up: [Single instance approach]
	1. Instance with below app/language will be installed: 
		1. java-1.8*
		1. Jenkins
		2. Git 
		3. codeQL 
		
	2. Actions flow:
		1. Git repository change trigger event
			a. clone repo
			b. Initialize the CodqQL DB.
					[note]: error prompt area
			c. Trigger the codeql Scanning.
			d. report from console


#### 2.  BeSman integration           

 I) How to bring up CodeQL inside BeSman

1. As plugin
 * Integrate VSCode tool while setting up BeSman environment. `done`
 * Perform command line install of CodeQL plugin `hold`

2. With cli
  * Download and install CodeQL and related repos. ```done```
  * Create ansible playbook for above activity. `done`
  * Integrate the same with bes tool. `done`
  * Testing and release `ongoing`


  3. As ci/cd
   * Extended version of cli mode
   * Along with cli mode configuration, there will be, 
       a. Jenkins [with plugin: Github]
       b. git
   * Integration should be set up by user. 


  

           II) Setting up playbook for specific bes tech stack

                  1. Configure custom rules and extra configuration for this particular Tech stack.

                  2. Sequence of steps defining the steps to be done to do scan with CodeQL under besman.

                  3. Publish playbook (security assessment playbook for that specific Tech stack) with this info through JuPyter notebook in to GitHub repo.

                       eg. Security assessment playbook - Java Spring  

          A Security assessment playbook comprise of playbook execution results from multiple scanning tools to the application under consideration, eg. Java Spring

                Security assessment playbook - Java  Spring  

                    [

                       O/P 1 - Playbook execution Result - CodeQL.

                    ]

 
#### 3.  Additional topics

Design/spec for Be-Secure components/artifacts

              1. Ansible role W.R.T CodeQL artifacts saving and pushing to GitHub/GitLab

              2. Env/template(BeSman) scripts for setting up the CodeQL

              3. Sample playbook for security assessment

              4. Define the output format for publishing  CodeQL scan results           [With a futuristic view of integrating with dashboard]