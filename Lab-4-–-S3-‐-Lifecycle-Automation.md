<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🗂️ Scenario: S3 Lifecycle Management</h1><h2>🎯 Objective</h2><p>Configure <strong>Amazon S3 Lifecycle Rules</strong> to automatically transition, expire, and manage objects based on their age and version history.</p><hr><h1>📋 Requirements</h1><p>Create the following lifecycle rules:</p>
Prefix | Action | Timing
-- | -- | --
logs/ | Transition to Standard-IA | After 30 days
logs/ | Transition to Glacier Instant Retrieval | After 60 days
logs/ | Transition to Glacier Flexible Retrieval | After 120 days
logs/ | Delete objects | After 365 days
tmp/ | Delete objects | After 7 days
backups/ | Keep the latest 5 versions | Latest 5 versions
backups/ | Delete non-current versions | After 90 days

<hr><h1>📝 Activity 1 — Lifecycle Rule for <code inline="">logs/</code></h1><p>Create a lifecycle rule that applies to:</p><pre><code class="language-text">logs/
</code></pre><h3>Configure the following transitions:</h3><pre><code class="language-text">Day 0
  ↓
S3 Standard
  ↓
Day 30
  ↓
Standard-IA
  ↓
Day 60
  ↓
Glacier Instant Retrieval
  ↓
Day 120
  ↓
Glacier Flexible Retrieval
  ↓
Day 365
  ↓
Delete
</code></pre><h3>Requirements</h3><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Create a lifecycle rule for <code inline="">logs/</code></p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Transition objects to <strong>Standard-IA</strong> after 30 days</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Transition objects to <strong>Glacier Instant Retrieval</strong> after 60 days</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Transition objects to <strong>Glacier Flexible Retrieval</strong> after 120 days</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Expire/delete objects after 365 days</p></li></ul><hr><h1>🗑️ Activity 2 — Lifecycle Rule for <code inline="">tmp/</code></h1><p>Create a lifecycle rule that applies to:</p><pre><code class="language-text">tmp/
</code></pre><h3>Requirement</h3><p>Delete objects after <strong>7 days</strong>.</p><pre><code class="language-text">tmp/
  ↓
7 Days
  ↓
Delete
</code></pre><h3>Checklist</h3><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Create lifecycle rule</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Set prefix/filter to <code inline="">tmp/</code></p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Configure expiration after 7 days</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Verify the rule</p></li></ul><hr><h1>💾 Activity 3 — Lifecycle Rule for <code inline="">backups/</code></h1><p>Create a lifecycle rule for:</p><pre><code class="language-text">backups/
</code></pre><h3>Requirements</h3><ul><li><p>Keep the <strong>latest 5 versions</strong></p></li><li><p>Delete <strong>non-current versions</strong> after 90 days</p></li></ul><h3>Version Lifecycle</h3><pre><code class="language-text">backups/
    │
    ├── Version 1
    ├── Version 2
    ├── Version 3
    ├── Version 4
    ├── Version 5
    ├── Version 6  ← Latest
    └── ...
    
Keep:
    Latest 5 Versions

Delete:
    Non-current versions
    after 90 days
</code></pre><h3>Checklist</h3><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Enable bucket versioning</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Create lifecycle rule for <code inline="">backups/</code></p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Configure non-current version expiration after 90 days</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Configure retention of the latest 5 versions</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Verify the lifecycle configuration</p></li></ul><hr><h1>🔍 Verification</h1><p>After creating the lifecycle rules, verify that the bucket contains the following configuration:</p><pre><code class="language-text">S3 Bucket
│
├── logs/
│   ├── Standard-IA       → 30 Days
│   ├── Glacier Instant   → 60 Days
│   ├── Glacier Flexible  → 120 Days
│   └── Delete            → 365 Days
│
├── tmp/
│   └── Delete            → 7 Days
│
└── backups/
    ├── Keep Latest 5 Versions
    └── Delete Non-current Versions → 90 Days
</code></pre><hr><h1>🛠️ Troubleshooting</h1><p>If the lifecycle rules are not behaving as expected, check:</p><h3>1. Prefix / Filter</h3><p>Verify that the rule targets the correct prefix:</p><pre><code class="language-text">logs/
tmp/
backups/
</code></pre><h3>2. Versioning</h3><p>For the <code inline="">backups/</code> requirement, verify that <strong>S3 Versioning is enabled</strong>.</p><h3>3. Lifecycle Rule Status</h3><p>Verify that each lifecycle rule is <strong>Enabled</strong>.</p><h3>4. Transition Configuration</h3><p>Verify the transition days:</p><pre><code class="language-text">30 Days  → Standard-IA
60 Days  → Glacier Instant Retrieval
120 Days → Glacier Flexible Retrieval
365 Days → Delete
</code></pre><h3>5. Expiration Configuration</h3><p>Verify:</p><pre><code class="language-text">tmp/      → Delete after 7 days
backups/  → Non-current versions after 90 days
</code></pre><hr><h1>🎯 Expected Outcome</h1><p>After completing this activity, the S3 bucket should automatically manage objects according to their lifecycle:</p><pre><code class="language-text">              S3 Lifecycle Management
                       │
        ┌──────────────┼──────────────┐
        ↓              ↓              ↓
      logs/           tmp/         backups/
        │              │              │
        ↓              ↓              ↓
    30 Days          7 Days       Versioning
        ↓              │              │
 Standard-IA           ↓              ↓
        │           Delete        Latest 5
        ↓                             │
    60 Days                           ↓
        ↓                         Non-current
Glacier Instant                       │
        │                             ↓
        ↓                           90 Days
   120 Days                           ↓
        ↓                           Delete
Glacier Flexible
        │
        ↓
   365 Days
        ↓
      Delete
</code></pre><h2>✅ Learning Outcome</h2><p>You should be able to:</p><ul><li><p>Create S3 lifecycle rules</p></li><li><p>Configure storage-class transitions</p></li><li><p>Configure object expiration</p></li><li><p>Manage temporary files automatically</p></li><li><p>Manage non-current object versions</p></li><li><p>Reduce S3 storage costs through lifecycle automation</p></li><li><p>Configure different lifecycle policies for different prefixes</p></li></ul></body></html><!--EndFragment-->
</body>
</html>