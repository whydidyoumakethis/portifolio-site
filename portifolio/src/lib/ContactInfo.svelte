<script>
  import cv from "../assets/SaudAbuKhodairCV.pdf";

  // Replace these placeholders with your details and link destinations.
  let {
    location = "City, Country",
    email = "saud.t.abukhodair@gmail.com",
    linkRows = [
      [
        { label: "cv", href: cv },
        { label: "LinkedIn", href: "https://www.linkedin.com/in/saud-abukhodair/" },
        { label: "GitHub", href: "https://github.com/whydidyoumakethis" },
      ],
    ],
  } = $props();
</script>

<div class="py-4 text-center text-sm leading-normal">
  
  <p class="break-words">{email}</p>

  <nav aria-label="Profile links">
    {#each linkRows as row}
      <div class="flex flex-wrap items-center justify-center gap-x-1">
        {#each row as link, index}
          {#if index > 0}
            <span aria-hidden="true">|</span>
          {/if}
          <a
            href={link.href || undefined}
            aria-disabled={!link.href ? "true" : undefined}
            class="text-blue-600 hover:underline font-bold "
          >{link.label}</a>
        {/each}
      </div>
    {/each}
  </nav>
</div>
