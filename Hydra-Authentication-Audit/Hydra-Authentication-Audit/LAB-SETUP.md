# Hydra Authentication Audit — Lab Setup

## 1. Environment

| Component | Version / Configuration |
|---|---|
| Operating System | Kali Linux |
| Hydra | 9.7 |
| Python | 3.13.12 |
| Flask | 3.1.3 |
| Local server | 127.0.0.1:5000 |

## 2. Application Setup

A small Flask authentication application was created for controlled local security testing.

The application was restricted to the loopback address:

`127.0.0.1`

## 3. Verification Tests

### Test 1: Application Homepage
- Command: `curl http://127.0.0.1:5000/`
- Result: Homepage returned successfully.

### Test 2: Login Endpoint
- Command: `curl http://127.0.0.1:5000/login`
- Result: Login form returned successfully.

### Test 3: Successful Authentication
- Test account: `labuser`
- Result: `LOGIN_SUCCESS`

### Test 4: Failed Authentication
- Test account: `labuser`
- Incorrect password supplied.
- Result: `LOGIN_FAILED`
- HTTP response: 401 Unauthorized.

## 4. Authentication Logging

The Flask server displayed successful and failed authentication attempts in its terminal output.

## 5. Conclusion

The local authentication application was created and successfully verified. Both valid and invalid login attempts produced the expected responses.

The environment is ready for the next controlled authentication security assessment phase.
