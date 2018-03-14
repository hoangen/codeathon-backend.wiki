Please read the instruction how to install docker from here https://docs.docker.com/install/#time-based-release-schedule.

From terminal:

`$ docker run -it -p 5001:5001 --name codeathon-agent hoangen/codeathon2018:version2`

From the container command-line:

`$ cd ~/codeathon/codeathon-backend`

Update the latest source code:

`$ git pull`

Run the training program:

`$ python wide_deep/laundry.py --model_type=wide --test_data='/root/laundry_data/laundry.test1' --train_data='/root/laundry_data/laundry.train1`

The output of this training is a new model in
`/root/codeathon/codeathon-backend/upload/`
