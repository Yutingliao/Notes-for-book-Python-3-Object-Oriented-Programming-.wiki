**Welcome to the Notes-for-book-Python-3-Object-Oriented-Programming- wiki!**

Notes for Chapter 11 Testing OOP
======
### Unit testing
The Python library for this is called : `unittest`
```python
import unittest
class CheckNumbers(unittest.TestCase):
    def test_int_float(self):
        self.assertEquals(1, 1.0)

if __name__ == "__main__":
    unittest.main()
```
This code simply subclasses the `TestCase` class and adds a method that calls the `TestCase.assertEquals` method. This method will either succeed or raise an exception, depending on whether the two parameters are equal.










