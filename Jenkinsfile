
pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Starting the XGBoost project build...'

                bat '''
                if not exist fresh_test.py (
                    echo ERROR: fresh_test.py was not found.
                    exit /b 1
                )

                echo Project file found successfully.
                '''
            }
        }

        stage('Dependency Validation') {
            steps {
                echo 'Checking installed Python package dependencies...'

                bat '''
                "C:/Users/PROSPER/anaconda3/envs/xgboost-py311-test/python.exe" -m pip check

                if errorlevel 1 exit /b 1

                echo Dependency validation completed successfully.
                '''
            }
        }

        stage('Test') {
            steps {
                echo 'Checking Python environment and project libraries...'

                bat '''
                "C:/Users/PROSPER/anaconda3/envs/xgboost-py311-test/python.exe" --version

                if errorlevel 1 exit /b 1

                "C:/Users/PROSPER/anaconda3/envs/xgboost-py311-test/python.exe" -c "import numpy, pandas, sklearn, xgboost; print('All project libraries loaded successfully')"

                if errorlevel 1 exit /b 1

                echo Running the project Python script...

                "C:/Users/PROSPER/anaconda3/envs/xgboost-py311-test/python.exe" fresh_test.py

                if errorlevel 1 exit /b 1

                echo All project tests completed successfully.
                '''
            }
        }
        stage('Package') {
            steps {
                echo 'Preparing the XGBoost project for release...'

                bat '''
                if not exist release_package mkdir release_package

                copy /Y fresh_test.py release_package\\fresh_test.py
                if errorlevel 1 exit /b 1

                copy /Y requirements.txt release_package\\requirements.txt
                if errorlevel 1 exit /b 1

                copy /Y xgb_model.json release_package\\xgb_model.json
                if errorlevel 1 exit /b 1

                echo PROJECT FILES PACKAGED SUCCESSFULLY.
                '''
            }
        }
        stage('Archive') {
            steps {
                echo 'Archiving the release package...'
                archiveArtifacts artifacts: 'release_package/**', fingerprint: true
            }
        }
    }
}
