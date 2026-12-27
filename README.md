# AffectTTS

**Emotion-controlled speech synthesis** · 同一段文本、同一音色参考，对比 F5-TTS 与 Qwen3-TTS 的情感表达。

## [▶ 在线试听 · Listen to the samples](https://screamingtony.github.io/AffectTTS/)

Each pair uses the same text, voice reference and emotion label. The last example changes only the emotion label for Qwen3-TTS.

**开心 · Happy**  
The moment the music began, everyone recognized the song, moved closer to the stage, and started singing together with bright, excited voices.  
[F5](audio/happy-f5.wav) · [Qwen](audio/happy-qwen.wav)

**愤怒 · Angry**  
I told them repeatedly that this decision was unacceptable, yet they ignored every warning and created exactly the problem we worked so hard to prevent.  
[F5](audio/angry-f5.wav) · [Qwen](audio/angry-qwen.wav)

**悲伤 · Sad**  
She smiled politely as the others departed, then gathered the abandoned decorations alone and listened to the room become quiet again.  
[F5](audio/sad-f5.wav) · [Qwen](audio/sad-qwen.wav)

**惊讶 · Surprise**  
We lifted the old floorboard to repair a loose nail and discovered a sealed metal case containing letters from more than a century ago.  
[F5](audio/surprise-f5.wav) · [Qwen](audio/surprise-qwen.wav)

**中性 · Neutral**  
The committee reviewed the updated schedule, checked every remaining item, and agreed to circulate the final notes before the next meeting on Thursday afternoon.  
[F5](audio/neutral-f5.wav) · [Qwen](audio/neutral-qwen.wav)

**同句换情感 · Same text, different emotions**  
Once the forms have been signed, the front desk will scan each page, return the originals, and send a confirmation message within one business day.  
[Neutral](audio/contrast-neutral.wav) · [Angry](audio/contrast-angry.wav) · [Surprise](audio/contrast-surprise.wav)

## Release

Model code and weights: **Coming soon.**

This is the joint F5-TTS / Qwen3-TTS showcase. The earlier [standalone AffectF5 release](https://github.com/ScreamingTony/AffectF5) remains available.

All clips are selected, AI-generated English speech samples. No original voice or style recordings are distributed here. These samples illustrate individual outputs, not aggregate evaluation results.
