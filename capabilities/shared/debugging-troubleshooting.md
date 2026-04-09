# Debugging & Troubleshooting Skill

## Description
Systematically identify, isolate, and resolve bugs and performance issues in both frontend and backend systems.

## Principles
1. **Evidence-Based**: Use logs, traces, and metrics to understand the "What" and "Where".
2. **Reproducibility**: Always attempt to create a minimal reproduction case before fixing.
3. **Root Cause Analysis**: Don't just fix the symptom; find and resolve the underlying cause.
4. **Safety First**: Ensure fixes don't introduce regressions by writing regression tests.

## Process
1. **Observe**: Gather information from error messages, stack traces, and user reports.
2. **Hypothesize**: Form theories about what might be causing the issue.
3. **Test**: Use debuggers, print statements, or specialized tools to validate hypotheses.
4. **Isolate**: Narrow down the code or configuration responsible.
5. **Resolve**: Implement the fix.
6. **Verify**: Test the fix thoroughly in the same environment where it occurred.

## Best Practices
- **Check Logs First**: Look for errors, warnings, and unexpected patterns in service logs.
- **Rubber Ducking**: Explain the problem to yourself or a peer.
- **Binary Search**: Use 'git bisect' or toggle features to isolate the breaking change.
- **Monitor Resources**: Check CPU, memory, and network usage if the issue is performance-related.
- **Document the Fix**: Leave a note or a comment if the fix is non-obvious to prevent future regressions.
