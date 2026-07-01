
OPENCV_ROOT := C:/Userspace/opencv/opencv
OPENCV_JAR := $(OPENCV_ROOT)/build/java/opencv-4120.jar
OPENCV_LIB := $(OPENCV_ROOT)/build/java/x64

ifeq ($(USER),mh96160)
# regular debian install (in my case: MX linux based on Debian 13 'trixie')	
OPENCV_JAR := /usr/share/java/opencv4/opencv-4100.jar
OPENCV_LIB := /usr/lib/jni
PARM := --enable-native-access=ALL-UNNAMED
endif

ifeq ($(OS),Windows_NT)
CP := .;$(OPENCV_JAR)
else
CP := .:$(OPENCV_JAR)
endif


%.class : %.java
	javac -cp "$(CP)" $<

all : VideoStreamingServer.class VideoStreamingClient.class

clean :
	rm -f -v *.class

runserver : VideoStreamingServer.class
	java $(PARM) -Djava.library.path="$(OPENCV_LIB)" -cp "$(CP)" VideoStreamingServer

runclient : VideoStreamingClient.class
	java -cp "$(CP)" VideoStreamingClient localhost 8080



#/.
#/usr
#/usr/share
#/usr/share/doc
#/usr/share/doc/libopencv-java
#/usr/share/doc/libopencv-java/changelog.Debian.gz
#/usr/share/doc/libopencv-java/copyright
#/usr/share/java
#/usr/share/java/opencv4
#/usr/share/java/opencv4/opencv-4100.jar
#/usr/share/lintian
#/usr/share/lintian/overrides
#/usr/share/lintian/overrides/libopencv-java
#/usr/share/maven-repo
#/usr/share/maven-repo/org
#/usr/share/maven-repo/org/opencv
#/usr/share/maven-repo/org/opencv/opencv
#/usr/share/maven-repo/org/opencv/opencv/4.10.0
#/usr/share/maven-repo/org/opencv/opencv/4.10.0/opencv-4.10.0.pom
#/usr/share/maven-repo/org/opencv/opencv/debian
#/usr/share/maven-repo/org/opencv/opencv/debian/opencv-debian.pom
#/usr/share/java/opencv-460.jar
#/usr/share/java/opencv.jar
