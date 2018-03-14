Please read the instruction how to install docker from here https://docs.docker.com/install/#time-based-release-schedule.

From terminal:

`$ docker run -it -p 5001:5001 --name codeathon-backend hoangen/codeathon2018:version2`

From the container command-line:

`$ cd ~/codeathon/codeathon-backend`

Update the latest source code:

`$ git pull`

Run the server:

`$ FLASK_APP=controller.py flask run --port=5001 --host=0.0.0.0`
