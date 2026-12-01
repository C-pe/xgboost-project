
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
    }
}
