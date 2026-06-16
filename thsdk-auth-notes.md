# thsdk Auth Behavior Investigation

Date: 2026-06-16
thsdk version: 1.7.18 (globally installed)
Python: 3.13.5

---

## Summary

**thsdk does NOT require login credentials.** Calling `connect()` without any credentials works out of the box using built-in guest accounts.

---

## 1. How Credentials Are Handled

### 1.1 `connect()` Signature

File: `C:\Users\18065\...\site-packages\thsdk\base.py` line 284

```python
def connect(self, max_retries: int = 5) -> Response:
```

The `connect()` method accepts **only** `max_retries`. It does **not** accept `username`, `password`, or `timeout` parameters.

### 1.2 Credentials Are Passed via Constructor

Credentials are configured through the `THS` constructor's `ops` dict:

```python
# Constructor signature (thsdk.py line 23)
def __init__(self, ops: Optional[dict[str, Any]] = None):
```

**Passing credentials:**
```python
THS({'username': 'your_username', 'password': 'your_password', 'mac': 'your_mac_address'})
```

### 1.3 Credential Resolution Order (base.py line 34-57)

The constructor resolves credentials in this priority:

1. **Explicit `ops` dict** — if `username` AND `password` are both present in `ops`, they are used directly.
2. **Environment variables** — if `ops` has no credentials, checks `THS_USERNAME`, `THS_PASSWORD`, `THS_MAC` env vars.
3. **Random guest account** — if neither above provides credentials, calls `rand_account()` which picks a random entry from a hardcoded list of ~56 guest accounts (prefixed `thsguest_`).

---

## 2. Behavior Without Credentials (Guest Mode)

**Result: Works.** A guest account is auto-selected.

```python
from thsdk import THS
t = THS()
result = t.connect()
# -> Returns Response(success=True)
```

**Log output:**
```
✅ TCP成功连接到服务器 account:thsguest_kw5m3tki mac:ca:e8:b7:f7:be:da
⚠️  当前使用临时游客账户（仅供测试）
⚠️  临时账户可能随时失效，不适合生产环境使用
⚠️  建议使用您自己的账户以确保服务稳定性
```

### Guest Account Source

Defined in `_constants.py` lines 515-568 as `GUEST_ACCOUNT_ITEMS` — a list of 56 tuples:
```python
GUEST_ACCOUNT_ITEMS = [
    ("n35365t7", "29e9075556b7bcee6ecbc1e31e3d9bc6", "1a:6e:20:a4:6e:2d"),
    ...
]
```

Each tuple is `(username_suffix, password_hash, mac_address)`. The full username is constructed as `thsguest_<suffix>`.

The `rand_account()` function (line 571) randomly selects one:
```python
def rand_account():
    suffix, password, mac = random.choice(GUEST_ACCOUNT_ITEMS)
    return f"thsguest_{suffix}", password, mac
```

### Warning

Guest accounts come with a logged warning:
- Temporary — may expire at any time
- Not suitable for production use
- Users should configure their own accounts for stability

---

## 3. Behavior With Invalid Credentials

**Result: Fails gracefully with retries.**

```python
from thsdk import THS
t = THS({'username': 'test_user', 'password': 'test_pass', 'mac': '00:11:22:33:44:55'})
result = t.connect()
```

**Log output (retries with exponential backoff):**
```
❌ 第 1 次连接尝试失败: [thsdk]腾讯连接失败,验证账户 account:test_user
❌ 第 2 次连接尝试失败: [thsdk]服务器连接失败,验证账户 account:test_user
❌ 第 3 次连接尝试失败: [thsdk]腾讯连接失败,验证账户 account:test_user
```

**Error behavior:**
- Retries up to `max_retries` (default: 5) times
- Exponential backoff: `time.sleep(2**attempt)` — 1s, 2s, 4s, 8s, 16s
- Each attempt sends credentials to the C library (`lib_call("connect", params=self.ops)`)
- After all retries exhausted, returns a `Response` with `success=False`
- Does NOT hang forever (each attempt returns within a few seconds)

### Failed Response Object
```python
Response(success=False, error='错误代码: -4,查询失败, 连接失败 account:test_user', data=None, extra={})
```

---

## 4. Environment Variable Support

In addition to constructor `ops`, credentials can be set via:

| Env Variable | Purpose |
|---|---|
| `THS_USERNAME` | Your account username |
| `THS_PASSWORD` | Your account password |
| `THS_MAC` | Your machine's MAC address (optional, auto-derived if missing) |

If env vars are set but no `ops` dict is provided, they are used as the credentials.

---

## 5. Key Architectural Insight

The `ops` dict (including credentials) is **not** used by Python-side code for authentication. It is serialized and passed as a JSON `params` argument to a closed-source C library (`hq.dll` on Windows) via `lib_call("connect", params=self.ops)`. All actual authentication happens inside the C library.

This means:
- The `password` in `GUEST_ACCOUNT_ITEMS` is likely a pre-hashed value expected by the C library.
- The C library connects to 同花顺 (THS) servers over TCP.
- Guest accounts are officially provided by the THS service for trial use.

---

## 6. Conclusion

| Question | Answer |
|---|---|
| Does connect() require username/password? | **No** — works without any credentials using guest accounts |
| Where are credentials passed? | To the THS constructor: `THS({'username': '...', 'password': '...'})` |
| Error when credentials missing? | No error — falls back to guest account with a warning |
| Error when credentials invalid? | Returns `Response(success=False)` after retries |
| Is guest mode safe for production? | **No** — temporary accounts, may expire |
| Is guest mode suitable for development/testing? | **Yes** — works immediately with no setup |
