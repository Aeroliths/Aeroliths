<template>
  <div class="board-preview" aria-hidden="true">
    <div class="bp-bar">
      <span class="bp-player bp-player--a">
        <span class="bp-dot bp-dot--a" />
        <span class="bp-name">{{ $t('play.localMatch.p1') }}</span>
        <strong class="bp-score">3</strong>
      </span>
      <span class="bp-capture-note">7 &gt; 4</span>
      <span class="bp-player bp-player--b">
        <strong class="bp-score">2</strong>
        <span class="bp-name">{{ $t('play.localMatch.p2') }}</span>
        <span class="bp-dot bp-dot--b" />
      </span>
    </div>

    <div class="bp-grid">
      <div
        v-for="cell in cells"
        :key="cell.id"
        class="bp-cell"
        :class="[
          cell.owner ? `bp-cell--${cell.owner}` : 'bp-cell--empty',
          { 'bp-cell--captured': cell.captured, 'bp-cell--target': cell.target },
        ]"
      >
        <template v-if="cell.owner">
          <span class="bp-edge bp-edge--up">
            <span class="bp-bar-h" :style="{ width: `${cell.up * 10}%` }" />
          </span>
          <span class="bp-edge bp-edge--down">
            <span class="bp-bar-h" :style="{ width: `${cell.down * 10}%` }" />
          </span>
          <span class="bp-edge bp-edge--left">
            <span class="bp-bar-v" :style="{ height: `${cell.left * 10}%` }" />
          </span>
          <span class="bp-edge bp-edge--right">
            <span class="bp-bar-v" :style="{ height: `${cell.right * 10}%` }" />
          </span>

          <span class="bp-num bp-num--up">{{ cell.up }}</span>
          <span class="bp-num bp-num--right" :class="{ 'bp-num--win': cell.winRight }">{{ cell.right }}</span>
          <span class="bp-num bp-num--down">{{ cell.down }}</span>
          <span class="bp-num bp-num--left" :class="{ 'bp-num--lose': cell.loseLeft }">{{ cell.left }}</span>

          <span class="bp-elem" :class="`bp-elem--${cell.elem}`">{{ cell.elemLabel }}</span>
        </template>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
interface PreviewCell {
  id: number
  owner?: 'a' | 'b'
  up: number
  right: number
  down: number
  left: number
  elem?: 'fire' | 'water' | 'earth' | 'wind'
  elemLabel?: string
  captured?: boolean
  winRight?: boolean
  loseLeft?: boolean
  target?: boolean
}

const cells: PreviewCell[] = [
  { id: 0, owner: 'a', up: 4, right: 6, down: 3, left: 5, elem: 'fire', elemLabel: 'F' },
  { id: 1, owner: 'b', up: 3, right: 5, down: 6, left: 2, elem: 'wind', elemLabel: 'W' },
  { id: 2, up: 0, right: 0, down: 0, left: 0 },
  { id: 3, owner: 'a', up: 5, right: 7, down: 4, left: 2, elem: 'earth', elemLabel: 'E', winRight: true },
  { id: 4, owner: 'a', up: 4, right: 5, down: 6, left: 4, elem: 'water', elemLabel: 'A', captured: true, loseLeft: true },
  { id: 5, owner: 'b', up: 6, right: 3, down: 4, left: 5, elem: 'fire', elemLabel: 'F' },
  { id: 6, up: 0, right: 0, down: 0, left: 0, target: true },
  { id: 7, up: 0, right: 0, down: 0, left: 0 },
  { id: 8, up: 0, right: 0, down: 0, left: 0 },
]
</script>

<style scoped>
.board-preview {
  background: var(--color-bg-primary);
  border: 1px solid var(--color-border-light);
  border-radius: var(--radius-xl);
  padding: var(--spacing-md);
}

.bp-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--spacing-sm);
  margin-bottom: var(--spacing-sm);
  padding-bottom: var(--spacing-xs);
  border-bottom: 1px solid var(--color-border-lighter);
}

.bp-player {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  font-size: var(--font-xs);
  color: var(--color-text-muted);
}

.bp-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
}

.bp-dot--a { background: var(--owner-a); }
.bp-dot--b { background: var(--owner-b); }

.bp-name {
  font-weight: var(--font-medium);
}

.bp-score {
  font-family: var(--font-display);
  font-size: var(--font-md);
  font-variant-numeric: tabular-nums;
  color: var(--color-text-primary);
}

.bp-capture-note {
  font-family: var(--font-mono);
  font-size: 0.72rem;
  font-weight: var(--font-semibold);
  font-variant-numeric: tabular-nums;
  color: var(--color-accent-gold);
  padding: 2px 7px;
  background: var(--color-gold-subtle);
  border: 1px solid rgba(196, 154, 86, 0.3);
  border-radius: var(--radius-xs);
}

.bp-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 0.45rem;
  aspect-ratio: 1;
}

.bp-cell {
  position: relative;
  border-radius: var(--radius-md);
  border: 1.5px solid var(--color-border-lighter);
  background: var(--color-bg-darker);
  display: flex;
  align-items: center;
  justify-content: center;
}

.bp-cell--empty {
  border-style: dashed;
}

.bp-cell--target {
  border-style: solid;
  border-color: var(--color-border-brand);
  background: rgba(107, 150, 173, 0.08);
}

.bp-cell--a {
  border-color: var(--owner-a);
  background: var(--color-bg-secondary);
}

.bp-cell--b {
  border-color: var(--owner-b);
  background: var(--color-bg-secondary);
}

.bp-cell--captured {
  box-shadow: inset 0 0 0 1px rgba(88, 137, 186, 0.45);
}

.bp-edge {
  position: absolute;
  display: flex;
  justify-content: center;
  align-items: center;
  pointer-events: none;
}

.bp-edge--up,
.bp-edge--down {
  left: 16%;
  right: 16%;
  height: 3px;
}
.bp-edge--up { top: 4px; }
.bp-edge--down { bottom: 4px; }

.bp-edge--left,
.bp-edge--right {
  top: 16%;
  bottom: 16%;
  width: 3px;
  flex-direction: column;
}
.bp-edge--left { left: 4px; }
.bp-edge--right { right: 4px; }

.bp-bar-h {
  height: 100%;
  background: var(--color-accent-gold);
  border-radius: 2px;
}

.bp-bar-v {
  width: 100%;
  background: var(--color-accent-gold);
  border-radius: 2px;
}

.bp-num {
  position: absolute;
  font-family: var(--font-mono);
  font-size: 0.72rem;
  font-weight: var(--font-bold);
  font-variant-numeric: tabular-nums;
  color: var(--color-text-secondary);
  line-height: 1;
}

.bp-num--up { top: 11px; left: 50%; transform: translateX(-50%); }
.bp-num--down { bottom: 11px; left: 50%; transform: translateX(-50%); }
.bp-num--left { left: 10px; top: 50%; transform: translateY(-50%); }
.bp-num--right { right: 10px; top: 50%; transform: translateY(-50%); }

.bp-num--win {
  color: var(--color-accent-gold);
}

.bp-num--lose {
  color: var(--color-text-subtle);
}

.bp-elem {
  width: 22px;
  height: 22px;
  border-radius: var(--radius-xs);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-family: var(--font-mono);
  font-size: 0.65rem;
  font-weight: var(--font-bold);
  border: 1px solid transparent;
}

.bp-elem--fire {
  color: #e07b54;
  background: rgba(224, 123, 84, 0.14);
  border-color: rgba(224, 123, 84, 0.3);
}

.bp-elem--wind {
  color: #9ecae0;
  background: rgba(158, 202, 224, 0.14);
  border-color: rgba(158, 202, 224, 0.3);
}

.bp-elem--earth {
  color: #c49a56;
  background: rgba(196, 154, 86, 0.14);
  border-color: rgba(196, 154, 86, 0.3);
}

.bp-elem--water {
  color: #6b96ad;
  background: rgba(107, 150, 173, 0.16);
  border-color: rgba(107, 150, 173, 0.32);
}
</style>
