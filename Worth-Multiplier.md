# Worth Multiplier ( Experimental ) 

Worth multiplier changes both displayed worth and sell payout.

It is only active when:

```yml
worth_multiplier:
  enabled: true
```

## Formula
Final multiplier per item:

`global value × category multiplier × optional material multiplier`

## Example

```yml
worth_multiplier:
  enabled: true
  value: 1.0
  categories:
    ores: 2.0
    food: 1.0
    seeds: 0.5
  materials:
    DIAMOND: 3.0
```

## GUI
- Open with `/multiplier` or `/mult`.
- Everyone with `worthify.sell` can open.
- Editing multipliers requires `worthify.admin`.

---