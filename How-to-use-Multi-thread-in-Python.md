* https://openhome.cc/Gossip/JavaGossip-V2/ThreadSynchronized.htm multi-thread 裡的 synchrnization (同步) 介紹

* http://skiesblog.blogspot.tw/2010/01/threading-in-python.html multi-thread python implementation

`thread` module
===============

使用`thread.start_new_thread(function, args[, kwargs])`
第一個參數就是 thread function，第二個參數是我們要傳進去的資料(tuples)，
我們看一個簡單的例子：

```python
import thread
import time

def Threadfun(string, sleeptime, *args):
    while(True):
        print '{0}_{1}\n'.format(string, sleeptime)
        time.sleep(sleeptime)

if __name__ == "__main__":
    for i in range(1,5):
        thread.start_new_thread(Threadfun, ("ThreadFun", i))
    while(True):
        print 'MainThread {0}'.format(thread.get_ident())
        time.sleep(1)
```

使用`thread.allocate_lock()`加入lock object, 但先不在`Threadfun`裡使用它(即沒有同步的情況):

```python
import thread
import time

def Threadfun(string, sleeptime, lock, *args):
    while(True):
        print 'Enter_{0}\r\n'.format(string)
        time.sleep(sleeptime)
        print 'Leave_{0}\r\n'.format(string)

if __name__ == "__main__":
    lock = thread.allocate_lock() 
    thread.start_new_thread(Threadfun, ("ThreadFun1", 2, lock))
    thread.start_new_thread(Threadfun, ("ThreadFun2", 2, lock))

    while (True):
        pass
```
在`Threadfun`裡使用lock object來保護(即同步的情況):
```python
import thread
import time

def Threadfun(string, sleeptime, lock, *args):
    while(True):
        lock.acquire()  # add this line
        print 'Enter_{0}\r\n'.format(string)
        time.sleep(sleeptime)
        print 'Leave_{0}\r\n'.format(string)
        lock.release()  # add this line

if __name__ == "__main__":
    lock = thread.allocate_lock() 
    thread.start_new_thread(Threadfun, ("ThreadFun1", 2, lock))
    thread.start_new_thread(Threadfun, ("ThreadFun2", 2, lock))

    while (True):
        pass
```
* P.S. 根據 python 官方文件，`thread` module在 python 3.0 已經改為 `__thread`，可是還是建議使用高階的 threading module
* https://www.zhihu.com/question/19751023 python2和python3的換行問題,`\r\n`還是`\n`
