// The pipeline of sunlightlinux/ci, found by the Jenkins Organization Folder.
//
// It builds Sunlight packages with xbps-src on a Sunlight build machine,
// through slpkgs-build (infra/build/slpkgs-build, installed on the agent).
//
//   PACKAGES empty  build the templates that changed on slpkgs' next since
//                   the last successful run; this is what the poll starts
//   PACKAGES set    build those templates, e.g. "slinit linux7.3"
//
// Packages are built only from the main branch of this repository. Any
// other branch, and a pull request, stops after the Check stage.
pipeline {
    agent { label params.AGENT ?: 'sunlight' }

    parameters {
        string(name: 'PACKAGES', defaultValue: '',
               description: 'Templates to build, separated by spaces. Empty: what changed on slpkgs next.')
        choice(name: 'AGENT', choices: ['sunlight', 'sunlight2'],
               description: 'Build machine. Each keeps its own tree and its own record of what it built last.')
    }

    triggers {
        pollSCM('H/15 * * * *')
    }

    options {
        timestamps()
        timeout(time: 6, unit: 'HOURS')
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '50'))
    }

    environment {
        PACKAGES = "${params.PACKAGES ?: ''}"
    }

    stages {
        stage('Check') {
            steps {
                sh 'tools/check --strict'
            }
        }

        // Checked out only so that the poll sees a new tip of next. The
        // build itself runs in the agent's own tree, ~/slpkgs.
        stage('Watch slpkgs next') {
            when { branch 'main' }
            steps {
                dir('slpkgs') {
                    checkout scmGit(
                        branches: [[name: 'refs/heads/next']],
                        userRemoteConfigs: [[
                            url: 'https://github.com/sunlightlinux/slpkgs.git',
                            refspec: '+refs/heads/next:refs/remotes/origin/next'
                        ]],
                        extensions: [cloneOption(shallow: true, depth: 1,
                                                 noTags: true, honorRefspec: true)]
                    )
                }
            }
        }

        stage('Build packages') {
            when { branch 'main' }
            steps {
                sh '''
                    if [ -n "$PACKAGES" ]; then
                        slpkgs-build $PACKAGES
                    else
                        slpkgs-build --changed
                    fi
                '''
            }
        }
    }
}
