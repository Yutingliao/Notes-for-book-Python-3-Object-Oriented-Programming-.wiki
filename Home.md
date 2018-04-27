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


