# syntax = edrevo/dockerfile-plus

INCLUDE+ ./base/Dockerfile

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
  wget \
  ca-certificates \
  procps \
  tar \
  && rm -rf /var/lib/apt/lists/*

RUN wget -q https://corretto.aws/downloads/latest/amazon-corretto-25-x64-linux-jdk.deb && \
    apt-get update && apt-get install -y ./amazon-corretto-25-x64-linux-jdk.deb && \
    rm -f ./amazon-corretto-25-x64-linux-jdk.deb && \
    rm -rf /var/lib/apt/lists/*

ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
ENV PATH=${JAVA_HOME}/bin:${PATH}

RUN update-alternatives --install /usr/bin/java java ${JAVA_HOME}/bin/java 200 && \
    update-alternatives --install /usr/bin/javac javac ${JAVA_HOME}/bin/javac 200 && \
    update-alternatives --set java ${JAVA_HOME}/bin/java && \
    update-alternatives --set javac ${JAVA_HOME}/bin/javac

ARG MAVEN_VERSION=3.9.12
ENV MAVEN_HOME=/opt/maven
ENV PATH=${MAVEN_HOME}/bin:${PATH}

RUN wget -q -O /tmp/apache-maven-${MAVEN_VERSION}-bin.tar.gz \
      https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/${MAVEN_VERSION}/apache-maven-${MAVEN_VERSION}-bin.tar.gz && \
    tar -xzf /tmp/apache-maven-${MAVEN_VERSION}-bin.tar.gz -C /opt && \
    rm -f /tmp/apache-maven-${MAVEN_VERSION}-bin.tar.gz && \
    ln -s /opt/apache-maven-${MAVEN_VERSION} ${MAVEN_HOME}

RUN apt-get update && apt-get purge -y \
  'openjdk-*' \
  'default-jre*' \
  'default-jdk*' \
  && apt-get autoremove -y --purge && \
  rm -rf /var/lib/apt/lists/*

RUN code-server --extensions-dir ${VSCODE_SRV_DIR}/extensions \
  --install-extension vscjava.vscode-java-pack \
  --install-extension vscode.simple-browser

RUN apt-get clean && \
    dpkg -l | grep -q '^ii  sudo ' && apt-get remove --autoremove --purge -y sudo || true && \
    apt-get remove --autoremove --purge -y apt --allow-remove-essential && \
    rm -rf /var/lib/apt/lists/*

COPY ./java/settings.json ${VSCODE_SRV_DIR}/data/User/settings.json
COPY ./java/vscode/user-tasks.json ${VSCODE_SRV_DIR}/data/User/tasks.json

COPY ./java/devtools/h2-console.sh /usr/local/bin/h2-console
RUN chmod +x /usr/local/bin/h2-console

RUN chown -R ${USER}:${USER} ${VSCODE_SRV_DIR}

USER ${USER}
WORKDIR ${VSCODE_SRV_DIR}

RUN --mount=type=bind,source=./java/triggerproject/,target=./triggerproject \
  cd ${VSCODE_SRV_DIR}/triggerproject && mvn clean test && rm -rf /tmp/target

RUN git config --global credential.helper 'cache --timeout=10800' && \
    git config --global user.email student@crownlabs.polito.it && \
    git config --global user.name crownlabs

ENTRYPOINT [ "/start.sh" ]
