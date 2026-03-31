---
name: check-hydration
description: Check for React hydration mismatches in any page by comparing SSR output vs client defaults
user_invocable: true
tools: Bash, Read, Grep, WebFetch
---

# Check Hydration

Detect React hydration mismatches by inspecting server-rendered HTML output against expected client-side defaults. Catches the class of bugs where `useState` initializers read browser APIs (localStorage, window) during SSR.

## Usage

`/check-hydration [path]`

- `path` — The route to check (default: `/test/slide-player`)

## How It Works

1. Ensure dev server is running at `http://localhost:3000`
2. Fetch the raw server-rendered HTML via curl (no JS execution)
3. Compare SSR output against known client defaults
4. Report any mismatches that would cause hydration errors

## Behavior

```bash
export PATH="/c/Program Files/nodejs:$PATH"
cd "D:/VS Code/Claude/sfc-cpt-platform"

# Fetch SSR HTML
curl -s http://localhost:3000/test/slide-player > /tmp/ssr-output.html

# Check for common hydration pitfalls
python -c "
import sys

with open('/tmp/ssr-output.html') as f:
    html = f.read()

issues = []

# 1. Check no localStorage-dependent values in SSR
# The subtitle bar should use EN defaults (yellow text, Chinese subtitle)
if 'text-gray-300' in html and 'bg-black' in html:
    # Find the subtitle bar specifically
    import re
    subtitle_bars = re.findall(r'bg-black/90.*?</div>', html, re.DOTALL)
    for bar in subtitle_bars:
        if 'text-gray-300' in bar:
            issues.append('Subtitle bar has text-gray-300 (Chinese default) in SSR — should be text-yellow-300 (EN default)')

# 2. Check no stale slide position in SSR
# Counter should show slide 1 (or the lastPosition prop)
if 'font-mono' in html:
    counters = re.findall(r'font-mono[^>]*>(\d+)/(\d+)', html)
    for current, total in counters:
        if int(current) > 1:
            issues.append(f'Slide counter shows {current}/{total} in SSR — localStorage position leaked into SSR')

# 3. Check for React hydration warning markers
if 'suppressHydrationWarning' in html:
    # This is normal for Next.js root html/body, but suspicious elsewhere
    count = html.count('suppressHydrationWarning')
    if count > 2:
        issues.append(f'Found {count} suppressHydrationWarning attrs — may be masking hydration bugs')

# 4. Check that client-only content is not in SSR
if 'Resumed from slide' in html:
    issues.append('Resume toast rendered in SSR — should only appear after client hydration')

if issues:
    print('HYDRATION ISSUES FOUND:')
    for issue in issues:
        print(f'  [FAIL] {issue}')
    sys.exit(1)
else:
    print('No hydration issues detected.')
    print('  [PASS] Subtitle bar uses EN-default styling')
    print('  [PASS] Slide counter at expected position')
    print('  [PASS] No excessive suppressHydrationWarning')
    print('  [PASS] No client-only content in SSR')
    sys.exit(0)
"
```

## Common Hydration Pitfalls This Catches

| Issue | Root Cause | Fix |
|-------|-----------|-----|
| `text-gray-300` vs `text-yellow-300` | `useState` reads localStorage lang during SSR | Init with server-safe defaults, restore in useEffect |
| Slide counter shows saved position | `useState(() => readSavedState(...))` runs on server | Use `lastPosition` prop as initial, restore in useEffect |
| Resume toast in SSR | `resumed` state set in initializer | Only set `resumed` in client-side useEffect |
| Random/date-based content | `Math.random()` or `new Date()` in render | Move to useEffect or use server-provided values |

## When to Use

- After modifying any `useState` initializers in client components
- After adding localStorage/sessionStorage reads
- When you see "Hydration failed" errors in browser console
- As part of the `/verify-slide-player` pipeline
