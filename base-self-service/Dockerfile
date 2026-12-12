ARG tomcat_version=10 jdk=21
FROM usuit/banner-base:9-jdk${jdk}-tomcat${tomcat_version}

ENV APP_TYPE="self-service"
LABEL edu.usu.banner.appType="${APP_TYPE}"

COPY --chown=tomcat:tomcat \
		server.xml \
		context.xml \
		web.xml \
		/usr/local/tomcat/conf/

RUN mkdir /opt/banner/images
RUN mkdir /opt/banner/config
