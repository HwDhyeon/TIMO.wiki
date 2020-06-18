## 설명

**Python**은 기본적으로 **OS**의 영향을 받지않는 언어지만 OS별로 코드가 달라져야 할 경우 `platform` 패키지를 사용하여 코드를 분기한다.

## 예시

```python
import platform

if (operating_system := platform.system()) == 'Windows':
    print(operating_system)
elif operating_system == 'Linux':
    print(operating_system)
elif operating_system == 'Darwin':
    print(operating_system)
else:
    print('Unknown')
```