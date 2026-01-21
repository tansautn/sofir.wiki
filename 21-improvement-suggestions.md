# Improvement Suggestions

> **Đề xuất cải tiến cho core module**

## 1. BaseController Exception Handling

### Vấn đề

```python
# Line 65 in BaseController.py
except ModuleNotFoundError, TypeError, ValueError:
    pass
```

**Syntax error:** Python 3 yêu cầu tuple cho multiple exceptions.

### Đề xuất

```python
except (ModuleNotFoundError, TypeError, ValueError):
    pass
```

**Impact:** Critical - Code hiện tại sẽ raise SyntaxError.

---

## 2. Publisher Singleton Pattern

### Vấn đề

```python
# In BaseController.__init__
self.publisher = Publisher()  # Creates new instance
```

**Inconsistency:** Publisher là singleton nhưng được instantiate như normal class.

### Đề xuất

```python
# In BaseController.__init__
self.publisher = Publisher.instance()  # Use singleton accessor
```

**Impact:** Medium - Có thể tạo multiple Publisher instances thay vì dùng singleton.

---

## 3. WidgetManager Error Messages

### Vấn đề

Error messages không đủ context khi widget không tìm thấy.

### Đề xuất

```python
# In WidgetManager.get()
def get(self, widgetName: str):
    if widgetName not in self._widgets:
        raise UIError(
            f"Widget '{widgetName}' not found in {self.controller.__class__.__name__}. "
            f"Available widgets: {list(self._widgets.keys())}"
        )
    return self._widgets[widgetName]
```

**Impact:** Low - Improved developer experience.

---

## 4. Config Thread Safety

### Vấn đề

Config sử dụng QMutex nhưng không consistent trong tất cả methods.

### Đề xuất

Ensure tất cả public methods sử dụng QMutexLocker:

```python
def get(self, key, default=None):
    with QMutexLocker(self._lock):
        # Implementation
        pass

def set(self, key, value):
    with QMutexLocker(self._lock):
        # Implementation
        pass
```

**Impact:** Medium - Thread safety critical cho multi-threaded apps.

---

## 5. AbstractTask Retry Logic

### Vấn đề

Retry mechanism không có exponential backoff, có thể overwhelm services.

### Đề xuất

```python
class AbstractTask(QRunnable):
    def __init__(self, ..., retryBackoff='exponential'):
        self.retryBackoff = retryBackoff
    
    def _calculateRetryDelay(self, attemptNumber):
        if self.retryBackoff == 'exponential':
            return self.retryDelaySeconds * (2 ** attemptNumber)
        return self.retryDelaySeconds
```

**Impact:** Medium - Better resilience cho network/API tasks.

---

## 6. TaskChain Error Context

### Vấn đề

Khi task trong chain fails, không có context về previous tasks.

### Đề xuất

```python
class ChainContext:
    def __init__(self):
        self._data = {}
        self._taskHistory = []  # Track completed tasks
    
    def recordTaskCompletion(self, taskName, status, result=None):
        self._taskHistory.append({
            'task': taskName,
            'status': status,
            'result': result,
            'timestamp': datetime.now()
        })
    
    def getTaskHistory(self):
        return self._taskHistory
```

**Impact:** Low - Better debugging và error analysis.

---

## 7. ServiceLocator Type Hints

### Vấn đề

ServiceLocator không có type hints, khó sử dụng với IDE autocomplete.

### Đề xuất

```python
from typing import TypeVar, Type, Optional

T = TypeVar('T')

class ServiceLocator:
    def get(self, name: str, serviceType: Type[T] = None, default: Optional[T] = None) -> Optional[T]:
        """
        Get service with type hint support.
        
        Example:
            db = locator.get('database', DatabaseService)
            # IDE knows db is DatabaseService
        """
        service = self._singletons.get(name, default)
        return service
```

**Impact:** Low - Better developer experience.

---

## 8. PathHelper Caching

### Vấn đề

PathHelper tính toán paths mỗi lần call, có thể optimize với caching.

### Đề xuất

```python
from functools import lru_cache

class PathHelper:
    @staticmethod
    @lru_cache(maxsize=32)
    def rootDir():
        # Implementation
        pass
    
    @staticmethod
    @lru_cache(maxsize=32)
    def dataDir():
        # Implementation
        pass
```

**Impact:** Low - Minor performance improvement.

---

## 9. Logger Context Manager

### Vấn đề

Không có convenient way để log với temporary context.

### Đề xuất

```python
from contextlib import contextmanager

@contextmanager
def logContext(**kwargs):
    """
    Temporary logging context.
    
    Usage:
        with logContext(taskId=uuid, userId=123):
            logger.info('Processing')  # Includes taskId and userId
    """
    logger_with_context = logger.bind(**kwargs)
    try:
        yield logger_with_context
    finally:
        pass
```

**Impact:** Low - Better logging ergonomics.

---

## 10. TaskManager Bulk Operations

### Vấn đề

Không có API để add multiple tasks efficiently.

### Đề xuất

```python
class TaskManagerService:
    def addTasks(self, tasks: List[AbstractTask], scheduleInfo=None):
        """Add multiple tasks in one operation."""
        for task in tasks:
            self.addTask(task, scheduleInfo)
        return [task.uuid for task in tasks]
    
    def cancelTasks(self, uuids: List[str]):
        """Cancel multiple tasks."""
        for uuid in uuids:
            self.cancelTask(uuid)
```

**Impact:** Low - Convenience method.

---

## 11. Observer Pattern Async Support

### Vấn đề

Publisher không support async handlers.

### Đề xuất

```python
class Publisher:
    def notifyAsync(self, event: str, *args, **kwargs):
        """Notify subscribers asynchronously."""
        import asyncio
        
        async def _notify():
            for subscriber in self._getSubscribers(event):
                if asyncio.iscoroutinefunction(subscriber.update):
                    await subscriber.update(event, *args, **kwargs)
                else:
                    subscriber.update(event, *args, **kwargs)
        
        asyncio.create_task(_notify())
```

**Impact:** Medium - Support cho async/await patterns.

---

## 12. Config Validation

### Vấn đề

Config không validate values, có thể lead to runtime errors.

### Đề xuất

```python
from typing import Any, Callable

class Config:
    def __init__(self):
        self._validators = {}
    
    def registerValidator(self, key: str, validator: Callable[[Any], bool]):
        """Register validator for config key."""
        self._validators[key] = validator
    
    def set(self, key, value):
        # Validate before setting
        if key in self._validators:
            if not self._validators[key](value):
                raise ConfigError(f'Invalid value for {key}: {value}')
        
        # Set value...
```

**Impact:** Medium - Prevent invalid configurations.

---

## Summary

### Critical (Fix Immediately)
1. ✅ **BaseController Exception Handling** - Syntax error

### High Priority
2. ✅ **Publisher Singleton Pattern** - Consistency
4. ✅ **Config Thread Safety** - Thread safety
12. ✅ **Config Validation** - Data integrity

### Medium Priority
5. ✅ **AbstractTask Retry Logic** - Resilience
11. ✅ **Observer Async Support** - Modern patterns

### Low Priority (Nice to Have)
3. WidgetManager Error Messages
6. TaskChain Error Context
7. ServiceLocator Type Hints
8. PathHelper Caching
9. Logger Context Manager
10. TaskManager Bulk Operations

## Implementation Priority

**Phase 1 (Critical):**
- Fix BaseController exception syntax
- Fix Publisher instantiation

**Phase 2 (High):**
- Add Config validation
- Review thread safety

**Phase 3 (Medium):**
- Implement exponential backoff
- Add async support

**Phase 4 (Low):**
- Developer experience improvements
- Performance optimizations
