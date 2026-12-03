pipeline {
    agent any

    stages {
        stage('Install packages') {
            steps {
                sh '''
                    "$HOME/.local/bin/uv" venv --clear --python 3.12 .venv
                    "$HOME/.local/bin/uv" pip install --python .venv/bin/python -r requirements.txt
                '''
            }
        }

        stage('Check Python code') {
            steps {
                sh '.venv/bin/python -m compileall -q app.py'
            }
        }

        stage('Test website health') {
            steps {
                sh '''
.venv/bin/python - <<'PY'
from app import app

client = app.test_client()
response = client.get("/health")

assert response.status_code == 200, f"Expected HTTP 200, got {response.status_code}"
print("Website health test passed!")

homepage = client.get("/")
assert homepage.status_code == 200, f"Homepage returned HTTP {homepage.status_code}"
print("Homepage test passed!")
PY

                '''
            }
        }
    }
}