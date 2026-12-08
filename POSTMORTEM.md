# Software Failure Postmortem: Ariane 5 Flight 501

## 1. Incident Summary
- Date: June 4, 1996
- System Affected: ESA Ariane 5 Flight 501 launch vehicle and Inertial Reference System (SRI)
- Real-World Impact: About 37 seconds after launch, the rocket veered off course, broke apart, and self-destructed, destroying four Cluster satellites and causing roughly  million in losses.

## 2. Root Technical Cause
- An unhandled operand error (integer overflow) occurred in the SRI software when converting a 64-bit floating-point horizontal velocity value into a 16-bit signed integer.
- Ariane 5 horizontal velocity exceeded the 16-bit signed integer maximum (32,767).
- Exception handling for that conversion had been disabled to save CPU capacity, causing both inertial reference units to fail and send diagnostic bit patterns interpreted as flight data.

## 3. Violated Software Attributes & Ethics
- Violated Software Attributes: Dependability (reused Ariane 4 guidance alignment software ran past liftoff without validating Ariane 5 assumptions) and Maintainability (legacy code lacked updated boundary specifications and dead-code cleanup).
- Violated ACM/IEEE Code of Ethics Principles: Public (launching safety-critical software without full-range testing endangered property and safety) and Product (reusing modules past verified limits and disabling overflow exception traps fell short of engineering standards).

## 4. Preventive Controls
- Full-Envelope Simulation Testing: Run trajectory simulations using Ariane 5 flight profiles before launch rather than relying only on Ariane 4 test assumptions.
- Code-Reuse Audits & Static Analysis: Require static range checks, dead-code cleanup, and peer review in version control when reusing legacy modules, keeping critical exception traps active.
