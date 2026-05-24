FROM apache/superset:3.1.0

USER root

RUN /app/.venv/bin/python -m ensurepip && \
    /app/.venv/bin/python -m pip install psycopg2-binary

USER superset
