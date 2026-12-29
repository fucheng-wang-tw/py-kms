# Builds py-kms from the local checkout (the other Dockerfiles clone upstream master).
# Build context is the repository root, see compose.yaml.
FROM python:3.12-slim

# tzlocal is left out on purpose: pykms_Base.py labels the UTC request time as local
# time without converting it. Without the module it is logged correctly as UTC.
RUN useradd --system --no-create-home kms

COPY py-kms /opt/py-kms
WORKDIR /opt/py-kms
USER kms

ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
EXPOSE 1688/tcp

ENTRYPOINT ["python3", "pykms_Server.py"]
CMD ["0.0.0.0", "1688", "-V", "INFO", "-F", "STDOUT"]
