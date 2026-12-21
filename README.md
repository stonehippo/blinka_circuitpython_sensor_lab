# Micro Sensor Lab for CircuitPython

The Micro Sensor Lab is a little stack of sensors for use with a desktop computer, built up around an [Adafruit MCP2221](https://www.adafruit.com/product/4471) general purpose USB adapter board and the Adafruit Blinka library, which emulates [CircuitPython](https://circuitpython.org) on desktop and single board computer systems. The result is a compact stack of sensors that can be used for experimentation and hacking. This is useful in it's own right, since you can just write a little Python to get sensor data into your computer. It's also a nice input to interactive tools like [Processing](https://processing.org).

This code would also work fine with a standalone CircuitPython board. The beauty of using Blinka is the support it creates for moving from computer to microcontroller and back with little to no modifications to the code.

## Setup & Dependencies

These days, I uses[`uv`](https://docs.astral.sh/uv/) for managing my Python setups. I used to use `pyenv` + `pip`, but I'm finding that I prefer `uv` for speed and a bit more control.

The sensor lab uses Python 3.15. The dependencies for the project are in `pyproject.toml`, so the easiest way to get everything set up is like this:

```
git clone https://github.com/stonehippo/blinka_circuitpython_sensor_lab.git
cd blinka_circuitpython_sensor_lab
uv venv # set up a local virtualenv for the project
uv sync # install all dependencies
```

After that, you should be able to use the sensor lab. Connect it, then try the following.

```
export BLINKA_MCP2221="1" # let Blinka know which interface board we're using
python micro_sensor_lab.py
```

Don't forget to set the environment variable to enable the MCP2221 support in Blinka, or you'll get an error trying out the demo code. For more details on Blinka, take a look at [this guide from Adafruit for setting up the MCP2221](https://learn.adafruit.com/circuitpython-libraries-on-any-computer-with-mcp2221). 


### Other ways to install

If you're using a system Python install (you really should prefer a virtualenv) or `pyenv` + `pip`, I am keeping the `requirements.txt` up-to-date, so you can use that to install dependencies. This code should work with any Pyton >= 3.10.

With `pyenv` and `pyenv-virtualenv`:

```
pyenv install 3.15
pyenv virtualenv sensorlab
pyenv activate sensorlab
pip install -r requirements.txt
```