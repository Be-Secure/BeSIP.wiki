
End Objective:
              Create an env with CodeQL (BeSman env)

#### Main Content:

1 .  Study of CodeQL

              I) How do one use CodeQL

                    1. With ci/cd

                           * Todo: Creating a jenkins instance
                           * Todo: Configuring git 
                           * Todo: installing a codeql in the jenkins host or another host.
                           * Todo: script script for partikular code scanning.
                           * Todo: integrate script with jenkins 
                           * Todo: Run jenkins job and fine tone the CI/CD pipeline.

                    2. With cli mode
                           * Todo: installing a CodeQL in the jenkins host.

                    3. As an extension (in IDE)

                          * Todo: Install VScode
                          * Todo: install the CodeQL plugin
                          * Todo: Write run the query using run query space in provided by the plugin in ide.

            II) How do one configure CodeQL

                   1. List of configuration files

                   2. Plans/ideas on extending functionality by writing extra rules

 

2.  Besman integration           

            I) How to bring up CodeQL inside BeSman

                   1. As plugin

                   2. With cli

                   3. As ci/cd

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

 

3.  Additional topics

Design/spec for Be-Secure components/artifacts

              1. Ansible role W.R.T CodeQL artifacts saving and pushing to GitHub/GitLab

              2. Env/template(BeSman) scripts for setting up the CodeQL

              3. Sample playbook for security assessment

              4. Define the output format for publishing  CodeQL scan results           [With a futuristic view of integrating with dashboard]