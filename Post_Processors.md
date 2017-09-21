Post Processors inherit from the abstract base class
```python
    programy.processors.processing.PostProcessor
```
The class has a single method, process, which takes bot, client and the string to post-process and should return the processed string
```python
    class PostProcessor(Processor):
        def __init__(self):
            Processor.__init__(self)

        @abstractmethod
        def process(self, bot, clientid, string):
            pass
```