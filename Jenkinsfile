pipeline {
    agent any

    options {
        disableConcurrentBuilds()
    }

    parameters {
        choice(
            name: 'TEST_SUITE',
            choices: ['Quick', 'Full'],
            description: 'Choose which Helpdesk tests to run'
        )
        booleanParam(
            name: 'DEPLOY_TO_MINIKUBE',
            defaultValue: false,
            description: 'Deploy this build to my local Minikube cluster'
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

        stage('Smoke test Docker image') {
            steps {
                sh '''
                    set -eu

                    container_id=$(docker run -d "it-helpdesk-app:jenkins-$BUILD_NUMBER")
                    trap 'docker rm -f "$container_id" >/dev/null 2>&1 || true' EXIT

                    health_check='import urllib.request; response = urllib.request.urlopen("http://127.0.0.1:5000/health", timeout=2); assert response.status == 200'

                    for attempt in $(seq 1 15); do
                        if docker exec "$container_id" python -c "$health_check" >/dev/null 2>&1; then
                            echo "Docker smoke test passed: /health returned HTTP 200"
                            exit 0
                        fi
                        sleep 1
                    done

                    echo "Docker smoke test failed: /health did not return HTTP 200"
                    docker logs "$container_id"
                    exit 1
                '''
            }
        }

        stage('Deploy to Minikube') {
            when {
                expression { params.DEPLOY_TO_MINIKUBE }
            }
            steps {
                sh '''
                    set -eu

                    image="it-helpdesk-app:jenkins-$BUILD_NUMBER"
                    image_archive=$(mktemp)
                    trap 'rm -f "$image_archive"' EXIT

                    docker image save -o "$image_archive" "$image"
                    docker exec -i minikube ctr --namespace k8s.io \
                        images import - < "$image_archive"

                    docker exec minikube /usr/local/bin/kubectl \
                        --kubeconfig=/etc/kubernetes/admin.conf -n default \
                        set image deployment/helpdesk-jenkins "*=$image"

                    docker exec minikube /usr/local/bin/kubectl \
                        --kubeconfig=/etc/kubernetes/admin.conf -n default \
                        rollout status deployment/helpdesk-jenkins --timeout=120s

                    echo "Minikube rollout completed for $image"
                '''
            }
        }
    }
}