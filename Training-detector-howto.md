- Prepaire data for learning

1. Generate csv files from raw data and events json file.

./prepaire_all_parallel.py

At the end several files will be generated, one for each date. The structure of the file is described in prepaire.py

2. Postprocess generated files to generate one train.csv that will be used to train the model.

./post_prepaire_all_parallel.py

At the end the outTrain.mat file will be created that can be used to train model.

3. Train model

octave -q main.m ~/work/ml/BlindMotionProject/workspace/outTrain.mat /tmp/myresult01

Trains model using outTrain.mat and saves trained model to /tmp/myresult01 

- Generate events from sensors

1. Generate chunks of sensors data from a sensors file

./generate_events.py -i ~/work/ml/BlindMotionProject/Sensors/2014-11-26_SensorDatafile_smooth.csv -o ~/work/ml/BlindMotionProject/workspace/events_gen/data.csv -t ~/work/ml/BlindMotionProject/workspace/events_gen/time.csv

2. Convert data csv to data.mat

octave -q ~/work/ml/BlindMotionProject/code/detector/core/prepaire_events.m ~/work/ml/BlindMotionProject/workspace/events_gen/data.csv ~/work/ml/BlindMotionProject/workspace/events_gen/data.mat

3. Predict events

octave -q predict_events.m result.mat ~/work/ml/BlindMotionProject/workspace/events_gen/results/2014-09-18/data.mat ~/work/ml/BlindMotionProject/workspace/events_gen/results/2014-09-18/time.csv ~/work/ml/BlindMotionProject/workspace/events_gen/results/2014-09-18/out_y.csv ~/work/ml/BlindMotionProject/workspace/events_gen/results/2014-09-18/out_time.csv

3.1 Predict events multiple nets

octave -q predict_events_multi_nets.m ~/work/ml/BlindMotionProject/workspace/events_gen/results/2014-09-18/data.mat ~/work/ml/BlindMotionProject/workspace/events_gen/results/2014-09-18/time.csv ~/work/ml/BlindMotionProject/workspace/events_gen/results/2014-09-18/out_y.csv ~/work/ml/BlindMotionProject/workspace/events_gen/results/2014-09-18/out_time.csv ~/temp/delme/results/tmpswPfk2 ~/temp/delme/results/tmpVDDhI4 ~/temp/delme/results/tmpuesuiJ

4. Convert prediction to json

./post_process_events.py -d ~/work/ml/BlindMotionProject/workspace/events_gen/results/2014-09-18/out_y.csv -t ~/work/ml/BlindMotionProject/workspace/events_gen/results/2014-09-18/out_time.csv -o ~/work/ml/BlindMotionProject/workspace/events_gen/results/2014-09-18/events.json

5. Compaire actual events with predicted

./compaire_events.py -a ~/work/ml/BlindMotionProject/Events/20140918/all.json -p ~/work/ml/BlindMotionProject/workspace/events_gen/results/2014-09-18/events.json
