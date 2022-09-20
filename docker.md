How to create and push docker images

**Stepl:** Login to hub.docker.com<br />
`docker login`

**Step2:** Build the image<br />
`docker build -t airport-pilot-service .`

**Step3:** Verfiy<br />
`docker images`

**Step4:** Tag the docker image<br />
`docker tag airport-pilot-service sirajchaudhary/airport:airport-pilot-service`

**Step5:** Push the image to hub.docker.com<br />
`docker push sirajchaudhary/airport:airport-pilot-service`

Similarly build and push all docker images for other microservices.|