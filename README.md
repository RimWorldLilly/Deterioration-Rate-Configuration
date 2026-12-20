# Deterioration Rate Configuration

Adjusts the final environmental deterioration rate for Things in RimWorld 1.7.

## Settings

Open Options > Mod Settings > Deterioration Rate Configuration.

- Slider: 0x–10x.
- Default: 1.0x (vanilla rate).
- 0x disables deterioration through the vanilla environmental deterioration-rate calculation.
- 0.5x applies half the vanilla rate; 2x applies twice the rate.

The value is stored in Mod Settings and persists between game sessions.

## Implementation

A Harmony Postfix multiplies the final result returned by SteadyEnvironmentEffects.FinalDeteriorationRate by the selected factor. Vanilla eligibility and exposure calculations still run before the multiplier is applied.

This is an environmental deterioration-rate modifier, not a global damage modifier. It does not change direct damage from combat, explosions, fire, or unrelated systems.

## Requirements and original reference

- RimWorld 1.7.
- Harmony.
- Original Steam Workshop reference: https://steamcommunity.com/sharedfiles/filedetails/?id=2572281131
