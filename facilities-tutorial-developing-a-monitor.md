# What is a monitor
A monitor is a non-GUI class which main action would be to do something, periodically and notify any possible "listeners".

# Monitors anatomy
The base monitor class looks like this:

```python  
class Monitor():
    def __init__(self, **kwargs):
        # Where to store any data from this monitor
        self.workingDir = kwargs['workingDir']
        self.samplingInterval = kwargs.get('samplingInterval', None)
        self.monitorTime = kwargs.get('monitorTime', None)

        self._notifiers = []

        if kwargs.get('email', None) is not None:
            self._notifiers.append(kwargs['email'])

        if 'stdout' in kwargs:
            self._notifiers.append(PrintNotifier())

    def notify(self, title, message):
        for n in self._notifiers:
            if n: 
                n.notify(title, message)

    def info(self, message):
        self.notify("INFO", message)

    def initLoop(self):
        """ To be defined in subclasses. """
        pass

    def loop(self):
        self.initLoop()
        timeout = time.time() + 60. * self.monitorTime   # interval minutes from now

        while True:
            finished = self.step()
            if (time.time() > timeout) or finished:
                break
            time.sleep(self.samplingInterval)

    def step(self):
        """ To be defined in subclasses. """
        pass

    def addNotifier(self, notifier):
        self._notifiers.append(notifier)

```

The most important method of a monitor is 
```python
    def step(self):
        """ To be defined in subclasses. """
        pass

```
In this base class it is not implemented, but if you want to develop a monitor, better implement this method.
The **step()** method will be called from the **loop()** in a regular manner until a **self.monitorTime** is reached or it is intentionally stoped.

Optionally, you can code and **initLoop()** method that will be called before the loops start, suitable for some initializations.

Additionally, monitors follow and [observer pattern](https://en.wikipedia.org/wiki/Observer_pattern) where, any interested "listener/observer" could register and receive notifications form the monitor.

# Developing a monitor

Let's start coding something. Let's create a python file in our tutorial package to have and create there our new monitor class.

1. Add a python file to pyworkflow/em/packages/myfacility/

