---
title: Common Patterns and Tips
tags: [pinescript, patterns, tips, best-practices]
---

# Common Pine Script Patterns & Tips

## Multi-Timeframe (HTF) Data
```pinescript
htfClose = request.security(syminfo.tickerid, "D", close)
```

Use `barstate.isconfirmed` on HTF to reduce repainting.

## Arrays (very powerful in v5/v6)
```pinescript
var myArray = array.new_float()
array.push(myArray, close)
```

Useful for rolling calculations, storing levels, etc.

## Tables for Dashboards
```pinescript
var tbl = table.new(position.top_right, 2, 3)
table.cell(tbl, 0, 0, "RSI: " + str.tostring(rsi, "#.##"))
```

## Lines, Boxes, Labels (persistent drawings)
Use `var line myLine = na` then `line.set_*` on conditions. Great for S/R, ranges.

## Repainting Awareness
- `ta.valuewhen`, security with `lookahead=barmerge.lookahead_off`
- Avoid using `close` of current realtime bar for signals that trigger alerts prematurely.

## Performance
- Minimize security calls.
- Avoid heavy loops on every bar.
- Use `var` for things that don't need recalc every bar.

## Publishing
- Clear title + description.
- Example chart image.
- Open source when possible.
- Follow house rules.
- Add good default settings.

## Debugging Workflow
1. Compile errors → fix.
2. Add plots for every intermediate value.
3. Use `log.info()` (if available) or labels.
4. Test on replay / bar-by-bar.

See official docs for full language reference. Master a few patterns deeply rather than copy-pasting everything.
```

Now the APIs section.