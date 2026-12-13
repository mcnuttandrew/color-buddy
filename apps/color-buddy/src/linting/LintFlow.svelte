<script lang="ts">
  import { onDestroy, tick } from "svelte";
  import type { LintResult, LintProgram } from "color-buddy-palette-lint";
  import type { Palette } from "color-buddy-palette";
  import { lint } from "../lib/api-calls";
  import colorStore from "../stores/color-store";
  import EvalResponse from "../linting/EvalResponse.svelte";
  import IgnoreIcon from "virtual:icons/fa6-solid/eye-slash";
  import QuestionIcon from "virtual:icons/fa6-solid/circle-question";
  import ShowIcon from "virtual:icons/fa6-solid/eye";
  import { buttonStyle } from "../lib/styles";
  import configStore from "../stores/config-store";
  import Tooltip from "../components/Tooltip.svelte";
  import { dealWithFocusEvent } from "../lib/utils";
  import focusStore from "../stores/focus-store";

  import { typeToImg } from "../constants";
  let lintData: { results: LintResult[]; size: number }[] = [];
  async function runLints(pal: Palette) {
    const results = [];
    for (let i = 1; i <= pal.colors.length; i++) {
      const colors = pal.colors.slice(0, i);
      const subPal: Palette = { ...pal, colors };
      const lintResults: LintResult[] = await lint(subPal, true);
      results.push({
        results: lintResults.filter((x) => x.kind === "success" && !x.passes),
        size: i,
      });
    }
    lintData = results;
  }

  // ---- bump-chart style bands connecting the same lint across columns ----
  let container: HTMLDivElement;
  let bands: { id: string; d: string; color: string }[] = [];
  let svgWidth = 0;
  let svgHeight = 0;

  function colorForId(id: string) {
    let hash = 0;
    for (let i = 0; i < id.length; i++) {
      hash = (hash * 31 + id.charCodeAt(i)) | 0;
    }
    return `hsl(${Math.abs(hash) % 360}, 65%, 65%)`;
  }

  function computeBands() {
    if (!container) return;
    const box = container.getBoundingClientRect();
    const nodes = container.querySelectorAll<HTMLElement>("[data-lint-id]");
    // id -> col -> rect
    const byId = new Map<
      string,
      Map<number, { left: number; right: number; y: number }>
    >();
    let maxRight = 0;
    let maxBottom = 0;
    nodes.forEach((node) => {
      const id = node.dataset.lintId!;
      const col = Number(node.dataset.col);
      const r = node.getBoundingClientRect();
      const left = r.left - box.left + container.scrollLeft;
      const top = r.top - box.top + container.scrollTop;
      maxRight = Math.max(maxRight, left + r.width);
      maxBottom = Math.max(maxBottom, top + r.height);
      if (!byId.has(id)) byId.set(id, new Map());
      byId.get(id)!.set(col, {
        left,
        right: left + r.width,
        y: top + r.height / 2,
      });
    });
    const newBands: typeof bands = [];
    byId.forEach((cols, id) => {
      const sorted = [...cols.keys()].sort((a, b) => a - b);
      let d = "";
      let prevCol: number | null = null;
      for (const col of sorted) {
        const pt = cols.get(col)!;
        if (prevCol !== null && col === prevCol + 1) {
          const prev = cols.get(prevCol)!;
          const mid = (prev.right + pt.left) / 2;
          d += ` C ${mid} ${prev.y}, ${mid} ${pt.y}, ${pt.left} ${pt.y}`;
        } else {
          // start a new run (first appearance, or reappearance after a gap)
          d += ` M ${pt.left} ${pt.y}`;
        }
        d += ` L ${pt.right} ${pt.y}`;
        prevCol = col;
      }
      newBands.push({ id, d: d.trim(), color: colorForId(id) });
    });
    bands = newBands;
    // size the svg to the icons (not scrollWidth, which would include the svg
    // itself and so could never shrink)
    svgWidth = maxRight + 8;
    svgHeight = maxBottom + 8;
  }

  async function scheduleBands() {
    await tick();
    computeBands();
  }
  $: (lintData, container, scheduleBands());

  let resizeObserver: ResizeObserver | null = null;
  $: if (container && !resizeObserver) {
    resizeObserver = new ResizeObserver(() => computeBands());
    resizeObserver.observe(container);
  }
  onDestroy(() => resizeObserver?.disconnect());
  $: currentPal = $colorStore.palettes[$colorStore.currentPal];
  $: {
    if ($configStore.showSequenceEffects) {
      runLints(currentPal);
    } else {
      lintData = [];
    }
  }
</script>

<div class="border border-stone-200 bg-white m-2 min-w-0">
  <div
    class="flex justify-between items-center mb-2 bg-stone-100 pl-2 pr-1 py-1"
  >
    <div class="flex justify-center items-center">
      <span>Sequence Effects</span>

      <Tooltip>
        <div slot="content" class="text-sm italic max-w-md">
          For large palettes, you often only use the first few colors, and can
          accept some issues later in the palette. This shows you how many
          issues are present in the first N colors of your palette.
        </div>
        <button slot="target" let:toggle on:click={toggle} class="mx-2">
          <QuestionIcon class="h-4 w-4" />
        </button>
      </Tooltip>
    </div>
    <button
      class={`${buttonStyle} `}
      on:click={() =>
        configStore.setShowSequenceEffects(!$configStore.showSequenceEffects)}
    >
      {#if !$configStore.showSequenceEffects}
        <IgnoreIcon class="h-4 w-4" />
      {:else}
        <ShowIcon class="h-4 w-4" />
      {/if}
    </button>
  </div>
  <div
    class="flex gap-3 px-4 py-2 overflow-x-auto relative"
    style="width: 0; min-width: 100%;"
    bind:this={container}
    on:load|capture={computeBands}
  >
    {#if $configStore.showSequenceEffects}
      <svg
        class="absolute top-0 left-0 pointer-events-none"
        width={svgWidth}
        height={svgHeight}
        aria-hidden="true"
      >
        {#each bands as band (band.id)}
          <path
            d={band.d}
            fill="none"
            stroke={band.color}
            stroke-width="12"
            stroke-linecap="round"
            stroke-linejoin="round"
            opacity="0.45"
          />
        {/each}
      </svg>
      {#each currentPal.colors as color, index}
        {@const isFocused = $focusStore.focusedColors.includes(index)}
        <div class="flex flex-col items-center relative">
          <button
            class="flex items-center justify-center text-xs relative w-8 h-8"
            on:click={(e) => {
              focusStore.setColors(
                dealWithFocusEvent(e, index, $focusStore.focusedColors),
              );
            }}
          >
            <div
              class="transition-all w-8 h-8 rounded-full text-xs absolute {isFocused
                ? 'top-[-5px]'
                : 'top-0'}"
              style="background-color: {color.toHex()}"
            ></div>
            <div
              class:text-white={color.luminance() < 0.3}
              class="transition-all absolute {isFocused
                ? 'top-[2px]'
                : 'top-2'}"
            >
              {lintData[index]?.results.length || 0}
            </div>
          </button>
          <div>
            {#each lintData[index]?.results || [] as lintResult}
              {#if lintResult.kind === "success"}
                <div
                  class="flex items-center gap-2"
                  data-lint-id={lintResult.lintProgram.id}
                  data-col={index}
                >
                  <EvalResponse
                    {lintResult}
                    positionAlongRightEdge={true}
                    customWord={typeToImg[lintResult.lintProgram.group]}
                    customWordIsImg={true}
                  />
                </div>
              {/if}
            {/each}
          </div>
        </div>
      {/each}
    {/if}
  </div>
</div>
