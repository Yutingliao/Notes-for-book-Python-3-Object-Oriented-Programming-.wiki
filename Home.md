* https://github.com/pzxbc/good-good-study/wiki/%E4%BD%BF%E7%94%A8Github-Repository%E5%92%8CRepository-Wiki%E7%AE%A1%E7%90%86%E7%AC%94%E8%AE%B0%E4%B8%8E%E8%B5%84%E6%96%99 用github作notes操作常見問題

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

### Additional assertion methods
```python
import unittest
def average(seq):
    return sum(seq) / len(seq)
class TestAverage(unittest.TestCase):
    def test_python30_zero(self):
        self.assertRaises(ZeroDivisionError,average,[])
    def test_python31_zero(self):
        with self.assertRaises(ZeroDivisionError):
            average([])
if __name__ == "__main__":
    unittest.main()
```













