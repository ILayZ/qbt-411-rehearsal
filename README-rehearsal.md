# QBT #411 release-gate API rehearsal

Public source copied unchanged from ILayZ/QBT commit `2029adfc679dd435447465807d4c56f4a1f215a0`. The two evidence workflows use synthetic smoke steps with the exact required job and step names. Green here tests the gate against real GitHub Actions API records, not QBT integration tests or actual release publication. The verifier uses only the ephemeral read-only built-in Actions token. No tags, release assets, packages, or deployments are created.
