# Macbook
1. Command space - search for an app
2. Three fingers up: show desktops
3. Three fingers swipe: choose desktop
4. Open a new Chrome instance: Command space - terminal: 
```
open -na "Google Chrome" 
```
5. Install Homebrew
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
6. Install Docker
```
brew install bash-completion
brew cask install docker
brew install kubectl
brew cask install minikube
```
7. Login to docker 
```
Login: alanchu9222
Password: Level2 password
```
8. Verify Docker
```
alanchu@lucas-mac aws-node-rest-api-with-dynamodb % docker -v
Docker version 19.03.5, build 633a0ea
alanchu@lucas-mac aws-node-rest-api-with-dynamodb % docker-compose version
docker-compose version 1.24.1, build 4667896b
docker-py version: 3.7.3
CPython version: 3.6.8
OpenSSL version: OpenSSL 1.1.0j  20 Nov 2018
alanchu@lucas-mac aws-node-rest-api-with-dynamodb % docker-machine version
docker-machine version 0.16.2, build bd45ab13
alanchu@lucas-mac aws-node-rest-api-with-dynamodb % kubectl version --client
Client Version: version.Info{Major:"1", Minor:"17", GitVersion:"v1.17.0", GitCommit:"70132b0f130acc0bed193d9ba59dd186f0e634cf", GitTreeState:"clean", BuildDate:"2019-12-13T11:52:32Z", GoVersion:"go1.13.4", Compiler:"gc", Platform:"darwin/amd64"}

```
9. Install Java on MacOS
```
brew cask install java
java version
```
10. Check processes - Install processes
```
lsof -nP +c 15 | grep LISTEN
kill -9 <pid>
```
