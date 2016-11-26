Subscriptions README
==================

Manual setup guide
----------------

## Pre-conditions
# python3.4 and pip3 have to be installed in advance

# install virtualenv package using pip
pip3 install virtualenv

# clone the source from git
git clone https://github.com/MVytautas/subscription_demo.git && cd subscription_demo

# add VENV system variable
export VENV=$(pwd)/env

# initialize virtual environment
virtualenv -p python3.4 $VENV

# install setuptools
$VENV/bin/pip3 install --upgrade pip setuptools

# install all the packages by the pyramid app
$VENV/bin/python3.4 setup.py develop

# initialize database 
$VENV/bin/initialize_subscriptions_db development.ini

# activate virtual environment just in case
source $VENV/bin/activate

# run development server
$VENV/bin/pserve development.ini --reload

# view the project 
[browser] http://localhost:6543
