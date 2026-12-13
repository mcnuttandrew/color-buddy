<script lang="ts">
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

  import { typeToImg } from "../constants";
  let lintData: { results: LintResult[]; size: number }[] = [];
  async function runLints(pal: Palette) {
    const results = [];
    for (let i = 1; i < pal.colors.length; i++) {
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
  $: currentPal = $colorStore.palettes[$colorStore.currentPal];
  $: {
    if ($configStore.showSequenceEffects) {
      runLints(currentPal);
    } else {
      lintData = [];
    }
  }
</script>

<div class="border border-stone-200 bg-white w-full m-2">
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
  <div class="flex px-4 w-full overflow-x-auto">
    {#if $configStore.showSequenceEffects}
      {#each currentPal.colors as color, index}
        <div class="flex flex-col items-center">
          <div
            class="w-8 h-8 rounded-full flex items-center justify-center text-xs"
            style="background-color: {color.toHex()}"
          >
            <div class:text-white={color.luminance() < 0.3}>
              {lintData[index - 1]?.results.length || 0}
            </div>
          </div>
          <div>
            {#each lintData[index - 1]?.results || [] as lintResult}
              {#if lintResult.kind === "success"}
                <div class="flex items-center gap-2">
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
