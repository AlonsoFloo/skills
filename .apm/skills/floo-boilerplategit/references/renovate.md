# Renovate Reference Template (`renovate.json`)

```json
{
    "$schema": "https://docs.renovatebot.com/renovate-schema.json",
    "extends": [
        "config:best-practices",
        ":maintainLockFilesWeekly",
        "abandonments:recommended",
        "security:minimumReleaseAgeNpm",
        "group:allNonMajor",
        ":assignAndReview(AlonsoFloo)"
    ],
    "automerge": false,
    "pinDigests": true,
    "recreateWhen": "auto",
    "minimumReleaseAge": "10 days",
    "internalChecksFilter": "strict",
    "semanticCommits": "enabled",
    "rebaseWhen": "behind-base-branch",
    "timezone": "UTC",
    "prHourlyLimit": 6,
    "prConcurrentLimit": 6,
    "labels": [
        "renovate"
    ],
    "pre-commit": {
        "enabled": true
    },
    "git-submodules": {
        "enabled": true
    },
    "apm": {
        "enabled": true,
        "lockFileMaintenance": {
            "enabled": false
        }
    },
    "npm": {
        "lockFileMaintenance": {
            "enabled": false
        }
    },
    "vulnerabilityAlerts": {
      "enabled": true
    },
    "packageRules": [
      {
        "matchManagers": ["pre-commit"],
        "pinDigests": false
      },
      {
        "description": "asdf .tool-versions entries are plain versions: there is nowhere to write a digest",
        "matchManagers": ["asdf"],
        "pinDigests": false
      },
      {
        "description": "Files inside skills are hashed in apm.lock.yaml: a bump here breaks the APM audit",
        "matchFileNames": [".apm/**", ".agents/**", ".claude/**"],
        "enabled": false
      },
      {
        "matchUpdateTypes": ["patch"],
        "matchManagers": ["npm", "pip_requirements", "dockerfile", "docker-compose"],
        "groupName": "patch dependencies (automerge)",
        "automerge": true,
        "automergeType": "pr"
      },
      {
        "matchManagers": ["github-actions", "pre-commit", "apm"],
        "matchUpdateTypes": ["minor", "patch"],
        "groupName": "tooling non-major (automerge)",
        "automerge": true,
        "automergeType": "pr"
      },
      {
        "matchManagers": ["apm"],
        "automerge": true,
        "groupName": "APM dependencies"
      }
    ]
}
```
