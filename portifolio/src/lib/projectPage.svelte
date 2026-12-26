<script>
  import heroImg from "../assets/hero.png";

  let {
    award = "",
    link = "",
    linkLabel = "View source",
    images = [heroImg],
    title = "Project Title",
    body = "",
    technologies = "",
  } = $props();
  let currentIndex = $state(0);
/** @param {number} direction */
  function moveImage(direction) {
    currentIndex = (currentIndex + direction + images.length) % images.length;
  }
</script>

<div class="border-b py-6 first:pt-0 sm:py-0 mt-5">
  <div id="col" class="flex flex-row">
    <div id="intro-column" class=" bg-white w-full min-w-0">
      <div id="intro-container" class="flex flex-col gap-4 sm:flex-row sm:gap-0">
        <div class="group relative w-full aspect-4/3 shrink-0 self-start overflow-hidden sm:w-3/5 sm:aspect-square">
          {#each images as image, index}
            <img
              src={image}
              alt={`${title} — image ${index + 1}`}
              class="absolute inset-0 size-full object-contain"
              class:hidden={index !== currentIndex % images.length}
            />
          {/each}

          {#if images.length > 1}
            <button
              type="button"
              aria-label="Previous image"
              onclick={() => moveImage(-1)}
              class="absolute left-2 top-1/2 -translate-y-1/2 flex size-11 sm:size-8 items-center justify-center rounded-full bg-white/90 text-gray-900 text-xl cursor-pointer sm:opacity-0 group-hover:opacity-100 group-focus-within:opacity-100 [@media(hover:none)]:opacity-100"
            >‹</button>
            <button
              type="button"
              aria-label="Next image"
              onclick={() => moveImage(1)}
              class="absolute right-2 top-1/2 -translate-y-1/2 flex size-11 sm:size-8 items-center justify-center rounded-full bg-white/90 text-gray-900 text-xl cursor-pointer sm:opacity-0 group-hover:opacity-100 group-focus-within:opacity-100 [@media(hover:none)]:opacity-100"
            >›</button>
            <div class="absolute bottom-2 left-1/2 -translate-x-1/2 rounded-full bg-white/90 px-3 py-1 text-xs sm:hidden" aria-live="polite" aria-atomic="true">
              {currentIndex % images.length + 1} / {images.length}
            </div>
          {/if}
        </div>
        <div class="flex flex-1 min-w-0 flex-col gap-4 sm:gap-0 sm:pl-1.5">
          <div class="grow">
            <h2 class="font-bold border-b text-xl sm:text-base">{title}</h2>
            {#if award}
              <p class="pt-2 text-sm sm:text-xs font-bold text-purple-800">{award}</p>
            {/if}

            <div class="text-base leading-relaxed text-left pt-3 sm:text-xs sm:leading-normal sm:text-justify sm:pt-3.5">{body}</div>
            {#if link}
              <a href={link}
                class="inline-block my-2 text-sm sm:text-xs underline underline-offset-2 hover:text-purple-800">{linkLabel}</a>
            {/if}
          </div>
          <div id="content-column" class="">
            <div class="font-bold border-b w-fit sm:w-auto sm:mr-21">Tech used</div>
            <div class="text-sm leading-relaxed break-words pt-1.5 sm:text-xs sm:leading-normal">{technologies}</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>
