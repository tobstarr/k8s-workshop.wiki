# Google Container Engine

Initial setup
Duration: 5:00

* The instructor will provide you with a temporary username / password to login into Google Cloud Console.
* Login into the Cloud Console: https://console.cloud.google.com/ with the provided credentials.
* Make sure you select the project springio16-XXXX that was pre-created for you.

!(Image 1)[/gke_01.png]

* __Very Important__ - Visit each of these pages to kick-off some initial setup behind the scenes, such as enabling the Compute Engine API, and the Container Engine API:

!(Image 2)[/gke_02.png]

* Compute → Compute Engine → VM Instances
* Compute → Container Engine → Container cluster

You might see a new task appears on the bottom right corner, you don’t need to wait for them to finish to keep going.

Finally, using gcloud, set the default zone and project configuration:

	$ gcloud config set compute/zone europe-west1-c
	$ gcloud config set compute/region europe-west1

You can pick and choose different zones too. Learn more about zones in Regions & Zones documentation.

Note: When you run gcloud on your own machine, the config settings would’ve been persisted across sessions.  But in Cloud Shell, you will need to set this for every new session / reconnection.
