# Summary

The "BETTER_REVERB" patch is designed to override vanilla Super Mario 64's idea of reverb, which really is just nothing more than a basic echo effect. This patch aims to bring in a much more convincing soundscape that can make your hack's music and environment really stand out.

BETTER_REVERB uses an optimized CPU algorithm that makes it suitable for use with console hacks when fed the right parameters. Although, keep in mind that it will generally eat a fair bit of CPU when in use. It is important to be conservative with your preset parameter selections in CPU-heavy situations, especially if you want to support console. BETTER_REVERB's runtime demand on its own is always constant, and will not change unless the preset it's using changes. More details relating to performance can be found in the [presets section](https://github.com/HackerN64/HackerSM64/wiki/BETTER_REVERB-Documentation/#better_reverb-presets).

Note that this specific documentation only applies to HackerSM64 versions 2.1 or newer.

# Setup

To use BETTER_REVERB, uncomment the define that can be located in `include/config/config_audio.h`. To actually use in game, you must override the `SET_BACKGROUND_MUSIC` or `SET_MENU_MUSIC` commands in the level script with `SET_BACKGROUND_MUSIC_WITH_REVERB` or `SET_MENU_MUSIC_WITH_REVERB` respectively.

- `SET_BACKGROUND_MUSIC_WITH_REVERB` takes in four arguments:
  - `settingsPreset` - The vanilla reverb preset to be used with the sequence. When using your own BETTER_REVERB presets that are not set to fall back to the vanilla settings, this argument becomes relatively unimportant.
  - `seq` - The ID of the sequence you want to play for your area. To play no background music, submit this command with `SEQ_SOUND_PLAYER` as an input.
  - `reverbPresetConsole` - BETTER_REVERB preset ID to use when playing on console.
  - `reverbPresetEmulator` - BETTER_REVERB preset ID to use when playing on emulator.

- `SET_MENU_MUSIC_WITH_REVERB` takes in three arguments:
  - `seq` - The ID of the sequence you want to play for your menu. To play no background music, submit this command with `SEQ_SOUND_PLAYER` as an input.
  - `reverbPresetConsole` - BETTER_REVERB preset ID to use when playing on console.
  - `reverbPresetEmulator` - BETTER_REVERB preset ID to use when playing on emulator.

The list of BETTER_REVERB presets to choose from is defined in `src/audio/data.c` and can be edited to include custom presets as desirable. When using the vanilla level script commands without preset specifications, BETTER_REVERB preset 0 will always be selected (which by default is set to use vanilla reverb). There are eventual plans to integrate native support for this into fast64, which will eliminate the need for manually overriding the level script commands with custom exports.

# BETTER_REVERB Presets

### Parameters

BETTER_REVERB presets are located in `src/audio/data.c`. Here is a description of the parameters in order:

- `downsampleRate`
  - This value lowers the resolution of the incoming audio signal exponentially, which can help to lower game performance or reduce some higher frequencies in the response.
  - A value of 1 represents no downsampling, 2 cuts the sample rate in half, and 3 cuts it into a quarter. This also corresponds directly with memory requirements. Values larger than 3 are known to crash the game.
  - Values of 0 and below can be used to disable BETTER_REVERB entirely, and opt to use vanilla reverb instead. Opting for vanilla reverb can also be a good CPU saving measure if necessary.
  - Counterintuitively, larger downsample rates will hit the game's frequency limit much sooner and may hinder the effect on some sounds as a result, so lower values are typically recommended when it is affordable to do so.

- `isMono`
  - Reverb will be downmixed and processed only on the left channel, in order to create a mono signal.
  - This can help to nearly double performance, but really adversely affects the immersion of the soundscape.
  - It is almost never recommended to use this setting.

- `filterCount`
  - This represents the number of all-pass filters to use when processing the reverb.
  - Filter count must always be a multiple of and no less than 3, and will always be no greater than `NUM_ALLPASS` defined in `src/audio/syntheses.h`.
  - More filters provide additional quality and a more enriched sound at the cost of additional performance and memory usage.
  - When needing to optimize for performance, this is the first recommended value to decrease in most circumstances.

- `windowSize`
  - The sample size of the main reverb circular buffer.
  - This corresponds almost directly with sound delay. Larger values will take longer to circulate back to the beginning, which makes the sound feel more distant and open. Smaller values would be recommended for enclosed spaces.
  - Smaller values will also decay a bit faster than larger values.
  - A negative window size value will fall back to using the vanilla preset value. Values that are otherwise too small or too large will be automatically resized as necessary in order to not cause fatal issues in the game.
  - A window size of exactly 0 can be used to disable ALL reverb, including the effects of vanilla reverb. This will save a very significant amount of performance overhead, but is generally not recommended as it is atypical of even vanilla SM64 to do this.

- `gain`
  - How much of the final signal to retransmit back into the input circular buffer.
  - This corresponds almost directly with sound decay. Larger values will take much longer for the sound to fade out, and vice versa.
  - A negative gain value will fall back to using the vanilla preset value.
  - Be careful with this parameter; values that are too high can result in some terrible feedback!

- `gainIndex`
  - Advanced parameter; affects the signal immediately retransmitted back into the filter buffers.
  - Mostly used to tune the first 2 of every 3 filters.
  - Mid-high values typically yield the strongest effect.

- `reverbIndex`
  - Advanced parameter; affects the intensity of the signal transmitted into the next group of 3 filters.
  - Mostly used to tune the result coming from the last of every 3 filters.
  - The filters are cyclic, therefore using only one grouping of 3 filters does not render this parameter useless.
  - Be careful with this parameter; values that are too high can result in some terrible feedback!

- `*delaysL` and `*delaysR`
  - Advanced parameters; pointers to an array of values that represent buffer sizes of each respective filter.
  - Larger buffer sizes correspond to signal delay.
  - In general, these are best when each group of 3 filters is cumulatively similar between left and right but also not matching one another.
  - Larger buffers require allocating more memory in-game.

- `*reverbMultsL` and `*reverbMultsR`
  - Advanced parameters; pointers to an array of values that represent multipliers for the final output signal of each group of 3 filters.
  - This differs from `reverbIndex` in that it is only applied to the final output signal. `reverbIndex` does not get applied to the final output signal directly at all.
  - Differing left and right values can add a bit of stereo depth to your sound, but may be somewhat difficult to balance properly. When only using 3 filters, the left and right values will be averaged together to help counteract this potential imbalance.

### Additional Notes

- When using a set of demanding parameters for emulator, any emulators that are using a counter factor greater than 1 can suffer horribly and pretty much render the game unplayable. With no performance restrictions whatsoever, even counter factor 1 may not be good enough to run at full speed.
  - To get around this problem, please enable RCVI Hack in `include/config/config_rom.h`.
  - If you do not want to use RCVI Hack, try to keep your emulator presets in check with console-acceptable requirements, or just share the same preset between console and emulator (assuming said preset actually runs sufficiently on console).

- **IMPORTANT:** If after changing the parameters, you hear increasing noise followed by a sudden disappearance of reverb and/or scratchy audio, this indicates an s16 overflow.
  - If this happens, stop immediately and reduce the parameters at fault. This becomes a ticking time bomb, and may eventually result in _**destructively loud noise**_ if it reaches the point of s32 overflow.
  - Depending on the violating parameters chosen, you probably won't ever experience s32 overflow, but s16 overflow is still not a pleasant experience.
  - Checks to prevent this have not been implemented in order to maximize performance potential, so choose your parameters wisely. The current defaults are unlikely to have this problem.
  - Generally speaking, a sound that doesn't seem to be fading at a natural rate is a parameter red flag (also known as feedback).

- BETTER_REVERB requires a lot of memory, but you may not need to use all of it if you're interested in performance.
  - Memory allocation is defined by `BETTER_REVERB_SIZE` in `src/audio/synthesis.h`, and can be adjusted as needed to optimize and not waste memory usage.
  - To get a better idea of how much memory is actually being used at any point in time, enable `PUPPYPRINT_DEBUG` in `include/config/config_debug.h` and look at the Audio page.
  - If an insufficient amount of memory has been allocated, an assertion should be thrown that will trigger an immediate game crash. This is to prevent the alternative option, which most likely would manifest itself in the form of either an unrelated crash or some seriously unpleasant game audio.

- For a more specific perspective on roughly (albeit not exactly) what's going on under the hood, please reference [this diagram](https://freeverb3vst.osdn.jp/tips/REV_algo.jpg).

# Proper Application and Usage

The amount of reverb that gets processed can be controlled by three different elements:

- Area Presets
  - These values are defined in `levels/level_defines.h`.
  - Each area preset adds a static value to the amount of reverb that gets processed for every sound effect for that area (excluding sounds that disable reverb outright). These are the same echo parameters that can be set in fast64. Presets can only support up to three areas per level, so any areas beyond this will fall back to the third area's preset.

- Individual SFX
  - Mini sequences for every sound effect are defined in `sound/sequences/00_sound_player.s`.
  - For any sound you wish to adjust the presence of reverb to, apply the `.set_reverb` command appropriately. See examples of how other sounds use it to get a better feel behind how it works.

- M64 Sequences
  - Each individual sequence channel supports an Effect parameter that can be set to it. This command is represented by 0xD4 in the game. MIDI files that are imported into SEQ64 for conversion can also represent it with CC 91.
  - M64 sequence parameters are not influenced by area presets nor individual sfx parameters.

# Additional Help

Please ask any additional questions that are not covered satisfactorily by this documentation in the [HackerN64 Discord](https://discord.gg/brETAakcXr). BETTER_REVERB was implemented by ArcticJaguar725, who will be the most knowledgeable candidate to answer any individual questions.