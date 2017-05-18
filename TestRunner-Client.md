Test Runner is a utility client that allows you to run multiple tests against a fully loaded grammar without having to get into a complex Q&A session

There is one additional command line parameter

    --testdir [location of test files

The directory specified along with all subdirectories are searched for files ended in ".tests"

The format of each test file is as follows

    "QUESTION", "ANSWER1" [,"ANSWER2", .. "ANSWERN"]

An example being

    "LAST NAME", "MY LAST NAME IS BOT."
    "MIDDLE NAME", "MY MIDDLE NAME IS AIML."
    "FIRST NAME", "MY FIRST NAME IS Y."
    "FULL NAME",  "MY FULL NAME IS Y-BOT"

To execute the test runner, an example script exists within Y-Bot folder

    #! /bin/sh
    clear
    export PYTHONPATH=../../src:../../libs/MetOffer-1.3.2:.
    python3 ../../src/programy/clients/test_runner.py --test_dir ./tests --config ./config.yaml --cformat yaml --logging ./logging.yaml --debug
