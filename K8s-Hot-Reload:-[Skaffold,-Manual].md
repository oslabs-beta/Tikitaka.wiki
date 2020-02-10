This version includes a skaffold.yaml file for Kubernetes hot restarts:
It syncs the files in your local to kubernetes images, JUST USE FOR LOCAL ENVIRONMENT.
BEWARE: the K8s objects you define to Skaffold under `deploy` are going to be **deleted** from you local Kubernetes.  But you will have the yaml files so you can re create them by `kubectl apply -f ` everytime you start your dev environment.

You Can Download Skaffold via: `brew install skaffold`
You can run skaffold each time you start local k8s environment by: `skaffold dev`

If you do not want to use Skaffold:
You have to rebuild the image and push it to DockerHub and run `kubectl apply -f <filename>`
**also you have to change your yaml files to have `:latest` tag for your images in yaml files.