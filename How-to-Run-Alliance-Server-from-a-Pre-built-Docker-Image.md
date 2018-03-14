Please read the instruction how to install docker from here https://docs.docker.com/install/#time-based-release-schedule.

From terminal:

`$ docker run -it -p 5001:5001 -name codeathon-backend viethoang719/codeathon2018`

From the container command-line:

`$ cd /home/`

`$ FLASK_APP=controller.py flask run --port=5001 --host=0.0.0.0`
