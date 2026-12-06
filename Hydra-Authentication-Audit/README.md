# Hydra Authentication Security Assessment

**Status:** Completed

## Project Overview
A hands-on authentication security assessment using THC Hydra 9.7 against a locally hosted Flask training application.

The project demonstrates how password-auditing tools can identify weak or known credentials in a controlled environment and highlights the importance of authentication security controls.

## Lab Environment
- Operating System: Kali Linux
- Tool: THC Hydra 9.7
- Application: Python Flask 3.1.3
- Python: 3.13.12
- Target: `127.0.0.1:5000`
- Endpoint: `/login`

## Objectives
- Verify Hydra installation and supported modules.
- Build a controlled local authentication-testing environment.
- Perform a limited password-auditing exercise.
- Analyse the results.
- Document security recommendations.

## Methodology
1. Verified Hydra installation and version.
2. Created a local Flask authentication application.
3. Tested successful and unsuccessful login requests.
4. Prepared a small test wordlist.
5. Performed a controlled Hydra assessment against localhost.
6. Analysed the results and documented recommendations.

## Key Findings
- Hydra successfully communicated with the local login endpoint.
- Three candidate passwords were tested.
- One valid dummy credential pair was identified.
- The exercise demonstrated the risk of repeated login attempts without adequate protections.

## Security Recommendations
- Enforce strong and unique passwords.
- Implement login rate limiting.
- Consider progressive delays and account lockout protections.
- Enable multi-factor authentication.
- Monitor repeated failed login attempts.
- Use secure password hashing.

## Project Documentation

- [Lab Setup](./Hydra-Authentication-Audit/LAB-SETUP.md)
- [Methodology](./Hydra-Authentication-Audit/METHODOLOGY.md)
- [Assessment Results](./Hydra-Authentication-Audit/ASSESSMENT-RESULTS.md)

## Evidence

View the [Screenshots folder](./Hydra-Authentication-Audit/Screenshots/).

## Ethical Considerations
All testing was conducted against a deliberately configured local training application at `127.0.0.1`. No public or third-party systems were targeted.

## Conclusion
This project provided practical experience with Hydra's HTTP POST form module and demonstrated the importance of implementing effective authentication security controls.

**Author:** Iwuji Daniel M.
