pipeline {
    agent any

    parameters {
        choice(
            name: 'TEST_SUITE',
            choices: ['Quick', 'Full'],
            description: 'Choose which Helpdesk tests to run'
        )
    }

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

        stage('Test Helpdesk app') {         
            
            
            steps {
                sh 'docker build -t "it-helpdesk-app:jenkins-$BUILD_NUMBER" .'
            }
        }
            steps {
                sh '''
.venv/bin/python - <<'PY'
import os
import sqlite3
from contextlib import closing
from tempfile import TemporaryDirectory

with TemporaryDirectory() as temp_dir:
    db_path = os.path.join(temp_dir, "tickets.db")
    os.environ["DB_PATH"] = db_path

    from app import app

    client = app.test_client()

    health = client.get("/health")
    assert health.status_code == 200, f"Health returned HTTP {health.status_code}"
    print("Website health test passed!")

    homepage = client.get("/")
    assert homepage.status_code == 200, f"Homepage returned HTTP {homepage.status_code}"
    print("Homepage test passed!")

    if os.environ.get("TEST_SUITE") == "Quick":
        print("Quick checks passed. Skipping ticket creation test.")
        raise SystemExit(0)

    ticket = {
        "server": "lab-server-01",
        "issue": "Disk space is low",
        "priority": "High",
    }

    response = client.post("/add", data=ticket)
    assert response.status_code == 302, f"Expected redirect, got HTTP {response.status_code}"
    assert response.headers.get("Location") == "/", "Expected redirect to homepage"

    with closing(sqlite3.connect(db_path)) as conn:
        saved_tickets = conn.execute(
            "SELECT server, issue, priority, status FROM tickets"
        ).fetchall()

    expected = [("lab-server-01", "Disk space is low", "High", "Open")]
    assert saved_tickets == expected, f"Unexpected saved tickets: {saved_tickets!r}"
    print("Ticket creation test passed!")
PY
                '''
            }
        }             
        

        stage('Build Docker image') {
            steps {
                sh 'docker build -t "it-helpdesk-app:jenkins-$BUILD_NUMBER" .'
            }
        }
    }
}
 