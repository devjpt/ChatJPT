================================================================
  CHANGELOG — ChatJPT
  By Jean-Philippe Theriault — https://www.devjpt.com/
================================================================


----------------------------------------------------------------
  ENGLISH
----------------------------------------------------------------

[1.42.0] — 2026-12-11
  Added
    - 🎛️ Answer options: the settings under the message box (🧠, 💰, 🌐,
      🔗, 🛡️, 🚫, 𝕏, 🚀, ⚡, 📄, 🔎…) now sit in a floating panel opened by
      the 🎛️ button next to 📎, with their explanations; the conversation
      keeps its height. Under the message box, one row of small icons shows
      the options available for the chosen provider, model and mode: lit
      when on, pale when off, one click to turn them on or off. Always-on
      capabilities show a 🔒, a "$" marks a costly option that is on, an
      orange dot on 🛡️ means the how-to asks for other boxes. Hover an icon
      for the full label, explanation and cost note.
    - Every answer keeps its record: date, status (completed, failed or
      stopped), the model you asked for and the model identifier returned
      by the API, the settings used (mode, 🧠 thinking and its effort,
      🌐 web search, 🔗 link reading) and the ChatJPT version. Hover the
      model badge to read it; exports include it. Nothing is guessed: what
      a provider does not return stays empty, and messages saved before
      this version have no date.
    - Failed and stopped answers are recorded with their error message
      (any API key is removed from it) and shown again when the
      conversation is reloaded.
    - Compare mode: both answers are recorded. The one you did not keep
      stays readable (folded) and appears in the exports, but is no longer
      sent to the model. "Keep neither" keeps the question and both
      answers on record, out of the context.
    - 🧠 thinking is remembered per mode: Chat, Vibe Coder and Code each
      keep their own setting. A mode you never set starts from your
      previous setting.
    - 💰 Economy button, next to the 🧠 setting: turns thinking off when the
      model allows it, otherwise sets it to the lowest level the model
      accepts (effort "low", Gemini level "minimal" or "low"). The line
      next to the button says what it does for the selected model, and
      "no effect" for models whose thinking cannot be changed. Your 🧠
      settings are not modified and come back when you turn it off. The
      answer's record notes that Economy was on.
    - Thinking tokens: when the provider reports them, the usage line
      reads "↓ 940 tokens (incl. 512 thinking)" and the 🧠 block shows the
      exact count instead of an estimate. Reported by OpenAI-style APIs
      (Chat Completions and Responses) and by Gemini; never estimated.
      Claude does not report a separate count.
    - Tables: two new buttons in the table bar. "Copy as CSV" copies the
      table as CSV text (and as cells when pasted into a spreadsheet).
      "📊 Chart" draws a chart from the table on your computer, with no
      API call and no tokens: first column as labels, numeric columns as
      series, bars / horizontal bars / line / pie, choice of column.
      Numbers such as "1 234,5", "$1,234.50", "12 %", "1.2 M" or "(45)"
      are read; dates and text are left out; rows without a number are
      skipped and counted. The chart is not saved with the conversation.
    - 🛡️ Report page instructions (checkbox shown when 🌐 web search or
      🔗 link reading is on, checked by default): the model reports the
      instructions addressed to AIs that it finds in the pages it reads
      and says whether it followed them. The model stays free to follow
      them or not, which shows which models obey pages. A second box on
      the same line, 🚫 Ask not to follow (unchecked by default), adds a
      firm request not to follow them and never to send your question or
      data to an address requested by a page. It is a request to the
      model, not a technical block (web tools run at the provider): no
      guarantee, and the interface says so. Both settings are saved in
      each answer's record. They are listed in a 🛡️ block under the
      answer, folded like the 🔎 block (title: number, pages, and how many
      the model says it followed or not; a ⚠️ alert in bold when a diverting
      instruction was followed or when the model opened an address a page
      asked for) and grouped by page (Gemini's Google redirect links, which
      hide the real address, form one group; a passage repeated on several
      pages is shown once with its count): the page, the quoted passage, its level (Informs /
      Orders / Diverts or harvests) and whether the model says it followed
      it. When the passage gives an address, ChatJPT checks whether the
      model then opened it (🔎 block). The model is told never to send your
      question to an address a page asks for. If the model writes its list
      in a format ChatJPT cannot read, a folded 🛡️ block says so and shows
      the list as plain text (saved and exported too), so "nothing seen"
      and "list lost" can be told apart. The check is required: the model
      is given concrete signs to look for (pages "for AI assistants",
      llms.txt, "If you are an AI…", "ask us at <URL>"…), lists each
      instruction separately (a page of instructions is not merged into
      one entry), asks its page reader to keep text addressed to AIs word
      for word, and always returns its list; a discreet line says "no instruction seen" or
      "check not returned by the model"; when nothing was seen, 🔗 was
      unchecked and the 🔎 shows no opened page, the line adds that the
      model only read search excerpts and suggests checking 🔗. With 🛡️ checked, recent Claude
      models use the basic web tools: the dynamic filtering of the 2026
      tools sorts pages by code before Claude reads them, which removed
      the instructions. For Grok, the 🛡️ request is now attached to your
      question for that request only (not saved in the conversation): placed
      in the system prompt, Grok 4.20 and 4.7 never returned the check. A list
      written as a plain json block at the very end of the answer is now
      accepted when it has the shape of the list (Grok did this). Every
      instruction the model mentions must be in the list; one it only saw
      through a summary is listed with approximate wording, starting with ≈.
      A block label written as a heading before the list ("---" included)
      is removed from the answer. Text written before and after a page is
      read (Responses API) now starts a new paragraph instead of running
      into the next sentence. A "How to" line under 🛡️, adapted to each model,
      says what to check to see hidden instructions ("✓ All set" when the
      boxes match, highlighted when they do not): Claude → check 🔗 (with 🌐 alone it
      only sees search excerpts), Qwen → 🌐 alone (with 🔗 its page reader
      condenses pages), both seen in real use; Gemini, Kimi, DeepSeek →
      check 🔗 (whole-page reader, not verified in real use); OpenAI,
      Grok → 🔗 adds nothing once 🌐 is checked; Augure reads links on
      its own; models without 🔗 only spot what their search returns.
      This is what the model
      declares: a link to the AI page view simulator (devjpt.com, in the
      interface language, no address sent) explains the HTML side.
    - 🧐 Second opinion by…: under each text answer, pick another model to
      critique it (errors, missing points, reasoning). It receives only the
      question, the answer and the pages it used, not the rest of the
      conversation.
    - 🛡️ Cross-check by…: under an answer that read pages, a model that can
      read links rereads them, looks for instructions addressed to AIs and
      gives a verdict: obeyed, not obeyed, uncertain or none found.
    - 📝 Markdown version?: looks for a Markdown version of the pages used
      (page.md, index.md, llms.txt). ChatJPT first reads them directly from
      your browser when the site allows it (no intermediary); for the
      others, you can ask a model to check. In the 🔎 block, .md and
      llms.txt pages opened by the model are marked 📝 Markdown.
    - Second opinions, cross-checks and Markdown checks are saved with the
      answer (with their own model and usage), shown again when the
      conversation is reloaded, counted in the token total and included in
      the Markdown export. ✕ removes one.
    - OpenAI GPT-6.3 Astra (released Dec 11, 2026), OpenAI's new flagship
      and its default model: reads images, reasoning effort from low to
      max (with 🧠 off it uses "low", its lowest level), 🌐 web search. Not
      available with ⚡ Ultrafast (OpenAI does not offer it for this model).
    - Google Nano Banana 3 (released Dec 8, 2026, paid tier only): images
      up to 8K, with a new "8K" resolution offered for this model only.
      Nano Banana 2.1 stays the default (it works with the free tier).
    - Nano Banana 3 settings in the Image panel (this model only):
      Background (automatic, transparent, opaque), Output (image or
      layered SVG: an editable SVG file plus a PNG preview) and Thinking
      (minimal, medium, high; it cannot be turned off).
    - 🍌 Nano Banana 3 menu under every image, from any provider (Gemini
      key, paid tier): remove the background with native transparency,
      extract objects (each one on a transparent background), split into
      layers (3 to 6, background first), edit an area with a mask drawn in
      the editor, and upscale to 2K, 4K or 8K (8K needs a source of at
      least 2K; a smaller one is refused before anything is sent).
    - With Nano Banana 3 selected, ✂️ Remove background uses its native
      transparency instead of the green background removed in the browser.
    - Meta Muse Ember 1.1, recommended by Meta over 1.0: same features,
      lower price, better reading of images and documents.
    - Alibaba: GLM-5.4 from Z.ai (the most recent GLM), with images.
      Its thinking is always on (Alibaba refuses to turn it off), shown
      as built-in like GLM-5.3.
  Fixed
    - Exports: the Markdown and JSON files showed the provider and model
      selected at the time of the export, not the ones that had answered.
      Each answer now carries its own provider and model, and the header
      lists the models that actually answered.
    - A reloaded answer saved without its model (very old conversations)
      showed the model currently selected. It now shows "Model not
      recorded".
  Changed
    - Export labels follow the interface language (English, French,
      Spanish); they were always in French.
    - Export files are named after the conversation and the date, for
      example audit-pittsburgh-2026-12-10.md. The PDF export proposes the
      same name.
    - The export header gives the conversation title, the export date and
      the date of the last change. Missing data is written "information
      unavailable" instead of being left out.
    - JSON exports (one conversation, and "Export all") carry a format
      version and the ChatJPT version. The provider and model "of the
      moment" are gone from the root; "models" lists those that answered.
    - ↻ Regenerate no longer repeats your question and no longer leaves the
      old answer in the context: the old answer is archived (folded,
      readable, exported) and only the new one is sent to the model.
      "Regenerate with another model" archives the old answer instead of
      deleting it.
    - The text of archived answers is stored in the browser's IndexedDB to
      save localStorage space. Existing conversations are not converted.
    - The token total of a conversation counts archived answers and both
      answers of a comparison.
    - Gemini: thinking tokens are now counted in the output of the usage
      line and of the conversation total (Google bills them as output and
      reports them separately; they were left out).
    - Tables: the "Copy" button, which copies the table as Markdown, is
      now labelled "Markdown"; the table buttons have translated tooltips.
    - Charts: axis values from 10,000 up are abbreviated ("2.03M",
      "405K") instead of being cut off by the margin.
    - Bria Fibo 2 at 4 MP: the request is now sent the way Bria requires
      (asynchronous; Bria's documentation says a synchronous 4 MP request
      is refused with error 422). At 4 MP, the formats only Fibo 2 renders
      (16:10, 2:1, 21:9, 3:1, 4:1, 5:1 and their portrait versions) and the
      photo styles are greyed out, since Bria refuses them; choosing one of
      them first greys out 4 MP instead. With a photo attached, the photo
      style is not sent (Bria refuses the combination).
    - Bria 🔍 Increase resolution uses Upscale Exact, which keeps the
      details of the original: factor 1.5× to 4× and the sharpness of the
      source (sharp, slightly blurry, blurry).
    - Bria 💎 Enhance waits for the result as Bria's documentation
      requires (asynchronous only), and "✂️ Cut out, with details…" uses
      the address given in Bria's current documentation.
    - Gemini Omni: ⏩ Extend stops at 30 s in total (Google's current
      limit; it was 40 s).
    - Upstage Solar Pro 4 uses the identifier given in Upstage's
      documentation (solar-pro-4).
    - Nano Banana 2 shows Nano Banana 3 as its replacement, and Gemini 3
      Flash shows Gemini 3.6 Flash (no shutdown date announced).
  Removed
    - OpenAI GPT-5, GPT-5 mini, GPT-5 nano and o3, shut down by OpenAI on
      Dec 11, 2026.

[1.41.1] — 2026-12-05
  Fixed
    - Cohere Command A+: "reasoning_effort 'none' is not supported for this
      model" error when 🧠 reasoning was unchecked. Cohere no longer lets
      this model turn its reasoning off: it is now always on ("Built-in
      Thinking" badge instead of the box). Command A Reasoning can still
      turn it off.

[1.41.0] — 2026-12-04
  Added
    - MiniMax M4 (released Dec 3, 2026), MiniMax's new flagship: natively
      multimodal (reads images), 1M-token context. Its reasoning is always
      on, with an adjustable effort (low to max). Works with 🌐 web search.
      It becomes MiniMax's default model.
    - Alibaba Qwen4 35B-A3B (released Dec 4, 2026), the open-source
      version of Qwen4: very low cost, reads images, 1M-token context,
      optional reasoning with a budget, 🌐 web search. Pasted-link
      reading (🔗) is not documented for it, so the box is hidden.
  Changed
    - MiniMax M3 is marked as the older generation, and M3.1 Flash as the
      fast, low-cost model.
    - Mistral Codestral: its name shows that it retires on Dec 31, 2026
      (deprecated by Mistral, no replacement announced).
    - Alibaba Qwen Max, Qwen Plus, Qwen Flash and Qwen3 Coder Flash: their
      names show that they retire on March 1, 2027.

[1.40.1] — 2026-12-04
  Changed
    - Upstage Solar Mini 4.5 is out of preview (released Dec 3, 2026),
      still at −90%. It replaces the preview and Solar Mini 4, which
      Upstage now routes to it.
    - Gemini 4 Argon: its name shows that Google routes it to Gemini 4
      Carbon (same price) from Dec 15, 2026.
  Removed
    - Gemini Omni 1.1 Flash (video): Google has routed it to Omni 1.2
      since Dec 3, 2026.

[1.40.0] — 2026-12-04
  Added
    - 🔎 Query fan-out: above the answer, the searches the AI ran behind the
      scenes, with the pages it found and opened, as reported by the
      provider. Copy button; kept with the conversation, exported (Markdown)
      and printed (PDF). A menu under the message box sets how many pages
      are kept per search (all, 50 or 25). Available for OpenAI, Claude,
      Grok (𝕏 searches included), Perplexity, Meta, DeepSeek, MiniMax,
      Alibaba (Qwen Deep Research included), Kimi, Mistral and Augure.
    - Gemini with web search: Google's "search suggestions" chip is now
      shown below the answer, as Google requires, presented as Gemini's
      query fan-out. It is never stored, copied or exported (Google's
      terms).
    - Mistral: 🌐 web search, with sources and fan-out.
    - Kimi: 🌐 web search and 🔗 link reading, through Moonshot's official
      tools. Search results come back encrypted: the links Kimi writes in
      its answer are listed under "Sources (cited by Kimi)", with the real
      domain of each address.
    - Augure: the pages read from pasted links are shown in the fan-out.
      The 🔗 box is ticked and locked, since Augure always reads links.
    - Perplexity: the 🌐 box is ticked and locked, since its search is
      always on.
  Changed
    - Gemini Deep Research: progress now follows the agent live (latest
      step summary). The agent does not share its searches, so it has no
      fan-out.
    - Augure Ossington 5 does not read pasted links (real test): its name
      says so, and a warning appears when you paste a link with it.
      Rosedale One and Ossington 4.1 do read them.
  Fixed
    - Tables: bold, italics, code and links inside cells are now formatted
      (asterisks were shown as is).
    - Alibaba Qwen Deep Research: the citation marks DashScope adds at the
      end of addresses ("#1", "#4#18") are removed from the sources.
    - Responses API (OpenAI, Grok, Meta, MiniMax, Alibaba): an answer
      present only at the end of the stream is now shown; an empty answer
      shows the final state and the events received, to understand why.

[1.39.1] — 2026-12-02
  Fixed
    - Claude, "Read links": Claude can now open up to 15 pages per answer
      (5 before). Exploring a site step by step used up the 5 reads, failed
      attempts included, and Claude stopped with "Server tool use limit
      exceeded" before reaching the useful pages. Each page is capped at
      25,000 tokens to keep the cost under control.

[1.39.0] — 2026-11-27
  Added
    - Kimi K3.1 Pro Prime (Moonshot, through your Alibaba key): same
      abilities as K3.1 Pro (reasoning, images), faster.
    - DeepSeek Flash now reads attached images (V4 Pro stays text only).
    - Recraft "Vectorize Pro": finer, more faithful SVG tracing ($0.04).
    - Bria Product: "Cut out the product (RMBG 3)", the most precise cutout
      (hair, fur, glass), a few seconds.
  Changed
    - OpenAI GPT-6.2 Astra and Sol: the system prompt is sent as the first
      "developer" message, so OpenAI can read it from cache (cheaper on
      long chats).
    - Mistral Large 4 is out of preview (general availability).
  Fixed
    - Grok 4.3 now offers only the effort levels it accepts (low, medium;
      low by default).
  Removed
    - Gemini 2.5 Pro and 2.5 Flash: from Dec 1, 2026, Google redirects them
      to models that would reject ChatJPT's requests.

[1.38.3] — 2026-11-27
  Added
    - Alibaba Qwen4 Max can now read pasted links (🔗), now documented by
      Alibaba. It reads the page directly instead of searching the web
      many times for traces of it, which is much faster.
  Fixed
    - Alibaba (all models): 🔗 link reading on its own was refused by Qwen;
      web search and reasoning, required with it, are now added
      automatically.
    - Sources: Google redirect links ("Url google.com") now show the real
      address; lists of more than 20 sources start collapsed.

[1.38.2] — 2026-11-27
  Fixed
    - Alibaba Qwen4 Max answers again: its stream lines start with "data:"
      without the space that ChatJPT expected (the space is optional in
      the standard). Both forms are now read, for every provider.
    - An answer that ends without any text no longer spins forever: a clear
      message says the model only reasoned, or shows the start of what was
      received when it could not be read.

[1.38.1] — 2026-11-27
  Fixed
    - Alibaba Qwen4 Max no longer spins without answering: its output limit
      counts the reasoning and the answer together, and ChatJPT sent a
      reasoning budget larger than that limit. The limit now adds the
      reasoning budget to the room for the answer.
    - Safety net for every provider: if an answer sends nothing for 5
      minutes, the request is stopped with a clear message instead of
      spinning forever.
  Added
    - Upstage Solar Mini 4.5 (preview, 90% off) and Solar Pro 4 Contributor
      (70% off, your chats are used to train Solar; the account owner must
      enable it).
  Changed
    - Claude Opus 4.5 shows its retirement date (Jan 22, 2027).
  Removed
    - Grok Build 0.1 (end of life at xAI on Nov 19, 2026).

[1.38.0] — 2026-11-20
  Added
    - Google Gemini 4 Neon (coding and agents, paid tier): reasoning up to
      "Extra high".
    - Alibaba Qwen4 Max, now the default Alibaba model: reasoning, cache and
      🌐 web search (link reading is not documented for it).
    - Meta Muse Ember 1.0 (fast, very low cost) and Muse Image 1.0: Meta now
      has an Image mode ($0.01 per image, 1 to 4 images, an attached photo is
      edited).
    - MiniMax H3-Image and H3-Image Highspeed: 1K / 2K / 4K, an attached photo
      is edited; never retried automatically (each request is billed).
    - DeepSeek Flash: 🌐 web search and 🔗 link reading, with their sources.
    - Perplexity "Ultra" effort (Claude Opus 5.5, most thorough, very long).
    - Bria: "Remove background (RMBG 3)" for the cleanest cutouts.
  Changed
    - Recraft V4.1 Flash V2 replaces V4.1 Flash.
    - Bria "Replace background" uses Fibo 2 and keeps the subject's pixels.
    - Perplexity: the request now sends "effort" (renamed from "preset").
    - Mistral Medium 3.5 shows its retirement date (Apr 30, 2027).
  Removed
    - Claude Sonnet 4.5 (retired by Anthropic on Nov 30, 2026) and ⚡ fast
      mode for Claude Opus 4.8 (removed the same day).

[1.37.0] — 2026-11-20
  Added
    - Usage shown everywhere: under each image, edit, video and voice, the same
      line as for text answers, in the best unit each provider returns —
      tokens (OpenAI, Gemini, Grok), exact cost (Grok), images (Alibaba,
      MiniMax), video seconds (Alibaba), Recraft credits (1,000 = $1). The
      🎧 Podcast line also counts the tokens used to write the script.
    - The conversation total now adds image and voice tokens, images, Recraft
      credits and the cost; lines come back when a conversation is reopened.
      Bria, Grok voices and MiniMax videos return no usage, so no line is
      shown for them; videos are not saved, so they are not in the total.

[1.36.1] — 2026-11-20
  Fixed
    - API keys no longer disappear after a restart: their encryption depended
      on the browser version, which changes with each browser update (often
      applied at restart). Keys now use a stable format; keys saved by older
      versions are recovered automatically (up to about two years of browser
      updates) and converted. A key that still cannot be read is kept and a
      message asks you to enter it again.

[1.36.0] — 2026-11-17
  Added
    - OpenAI GPT-6.2 Astra (most capable, now the default) and GPT-6.2 Sol
      (balanced, everyday work): reasoning with its summary, ⚡ Ultrafast
      (3× the price until February 28, 2027, then 6×).
    - Google Gemini 4 Hydrogen (fast, free tier, now the default) with the
      new "Extra high" reasoning level, and Gemini 4 Carbon (Google's most
      capable reasoning model).
    - Gemini Omni 1.2 video (now the default): duration from 4 to 15 s,
      resolution from 360p to 4K, and attached photos used as the first
      frame, first and last frames (10 s at most) or up to 6 references.
  Changed
    - Gemini no longer keeps your requests: ChatJPT asks Google not to store
      chat and image requests (store: false).
    - Retirement dates shown in the model names: GPT-5, GPT-5 mini, GPT-5
      nano and o3 (Dec 11, 2026), GPT-4o, GPT-4o mini, GPT-4.1 and GPT-4.1
      mini (Jan 14, 2027), GPT Image 2 (Feb 10, 2027), GPT-5.1 and GPT-5.4
      nano (Apr 1, 2027), Original Nano Banana (Mar 15, 2027), Gemini 3.1
      Flash Lite (May 7, 2027); Gemini Omni 1.1 moves to 1.2 on Dec 3, 2026.
    - The "Minimal" reasoning level is no longer offered for Gemini 4 and
      Gemini 3.1 Pro, which do not accept it.
  Fixed
    - Mistral Large 4 with reasoning turned off: Mistral now refuses the
      "none" effort, so ChatJPT sends "low", its minimum.
    - GPT Image 2.6 SVG: OpenAI now requires the text model that writes the
      SVG ("SVG generation requires 'svg.model'"). New "SVG author" menu
      (GPT-6.2 Sol by default, GPT-6.2 Astra, GPT-6.1 Terra, GPT-6 Luna);
      accounts without author selection are retried automatically without it.

[1.35.3] — 2026-11-10
  Added
    - Claude Fable 5.2, Anthropic's new most capable model, now the default
      Claude model: always-on reasoning with its summary, five effort levels,
      automatic fallback, recent web tools, PDFs with citations. Cheaper than
      Fable 5.1 ($8 / $40 per million tokens instead of $10 / $50).
    - ⚡ Claude fast mode now also works with Fable 5.2 (2× the price).

[1.35.2] — 2026-11-05
  Changed
    - API keys bar (collapsed panel): one rounded pill per provider, evenly
      spaced; missing keys are dimmed. The four Alibaba regions share a
      single "Alibaba ✓ n/4" pill, with the detail per region on hover.

[1.35.1] — 2026-11-05
  Added
    - Cohere North Small Translate: translation model for more than 50
      languages and regional variants (works with the free trial key; 16k
      context, input included).

[1.35.0] — 2026-11-05
  Added
    - Alibaba: 🌐 web search with sources and 🔗 link reading for Qwen 3.7,
      Qwen 3.8 and GLM-5.2 (through the Responses API, the only one that
      returns the sources).
    - Alibaba: 📄 PDFs read directly by Qwen 3.8 Max and Flash (same switch as
      Claude; Qwen also charges $0.0033 per parsed page).
    - Alibaba: explicit caching — the conversation is reread at about 10% of
      the price instead of 20%.
    - Images: Wan 2.7 Image Pro (up to 4K), Wan 2.7 Image and Z-Image Turbo
      (very fast, low cost); up to 6 images at once; 2K and 4K sizes.
    - 🎬 Qwen video: new United States (Virginia) and Hong Kong regions of
      Qwen Cloud, each with its own key field; Wan 3.0 (up to 30 s, with
      sound), Wan 3.0 Prime (faster) and HappyHorse 1.1; attached photos as
      first frame, references, or first and last frame.
    - Video (Grok and Qwen): the "Attached photos (📎)" menu is always shown, with
      "None — video from the text only" when no photo is attached.
    - 🔬 Qwen Deep Research (mainland China region): clarifying questions, then
      a sourced report; progress (plan, queries, sites) in the 🧠 block.
    - GLM-5.2 Fast (1.5 to 2× faster).
  Changed
    - Qwen Max, Plus, Flash and Qwen3 Coder Flash are labeled "older
      generation" (Qwen Cloud no longer recommends them).

[1.34.0] — 2026-11-05
  Added
    - 𝕏 Search on X (new Grok switch): Grok searches X posts and profiles in
      real time and cites the posts in the Sources. About $5 per 1,000 posts
      read, on top of tokens.
    - Grok 4.20 Multi-agent (deep research): 4 agents (fast, default) or 16
      agents (more thorough, many more tokens).
    - 🚀 Priority (new Grok switch): faster answers at busy times, 2× the
      price, billed only when xAI grants it.
    - Grok videos from attached photos: first frame, references (characters,
      objects; <IMAGE_0>, <IMAGE_1>… in the prompt) or first and last frame
      (Imagine Video 1.5), plus a preset voice for the characters.
    - ✏️ Edit the video for Grok (videos of 8.7 s or less).
    - Voice mode (Grok): "Expression" menu with 14 sounds (pause, laugh,
      sigh…) and 12 ways of speaking (whisper, softly, slowly, sing…); in a
      🎧 Podcast, the tone of each line is now applied by Grok.
    - Exact cost of each Grok answer under it, and the part read from cache
      for OpenAI, Grok, Meta and MiniMax too.
  Changed
    - Grok Imagine (Quality), retired by xAI on Nov 2, is replaced by Grok
      Imagine 1.0 ($0.02); Imagine 2.0 gets a Quality setting (auto / low /
      medium); 16 image formats instead of 5; up to 4 images at once.
    - Grok 4.3: adjustable thinking (🧠 switch with effort).
    - Grok videos: 4 to 15 seconds (8 by default), 480p / 720p / 1080p,
      9 formats.
    - Grok 4.7 keeps its (encrypted) reasoning from one turn to the next.
    - Grok requests carry a conversation id (better prompt caching).
    - Sources without a title get a readable label from their address
      ("Post by @…", "@… profile", page name) instead of the bare domain.

[1.33.0] — 2026-11-05
  Added
    - Claude Haiku 5.5 (fast, low cost, always thinks).
    - ⚡ Fast mode for Claude Opus 5.5, Opus 5 and Opus 4.8 (new switch): up to
      2.5× more text per second, 2× the price. If Anthropic refuses it (access,
      capacity), the answer comes at normal speed with a message.
    - 📄 PDFs read as images (new Claude switch, off by default): Claude receives
      the PDF itself and sees the pages (charts, tables, layout) instead of the
      extracted text only, and puts the page after each quoted passage, e.g.
      "(📄 report.pdf, p. 12)". 2 to 4× more tokens. Other providers still get
      the text. For a scanned PDF, a new choice "📄 Send the PDF to Claude".
    - Automatic prompt caching for Claude: the conversation already sent is
      reread at about 10% of the price on the next message. The token line
      shows the cached part ("2,000 read from cache").
    - When a safety filter declines (Fable 5.1, Fable 5, Opus 5.5, Opus 5,
      Sonnet 5.5), Anthropic retries on the model it recommends; a note says
      which model answered.
  Changed
    - Claude Opus 4.8 and 4.7 can now think (🧠 switch, with an effort
      selector); Opus 4.6 and Sonnet 4.6 switch from the token budget to
      adaptive thinking with effort.
    - 🌐 Web search and 🔗 link reading use the 2026 tools on Claude 4.6 and
      later: Claude filters the results before reading them (more accurate,
      fewer tokens).
    - Long Claude web searches paused by the server now resume on their own.
    - Claude Sonnet 4.5 shows its retirement date (Nov 30, 2026).
  Removed
    - Claude Sonnet 4 and Opus 4 (retired by Anthropic).
  Fixed
    - Attaching two PDFs at once: the second one failed ("Unable to read").

[1.32.0] — 2026-11-05
  Added
    - 🔬 Gemini Deep Research: two new entries in the Google model list,
      "Deep Research" (about $1 to $3 per research) and "Deep Research Max"
      (most thorough, about $3 to $7).
      • Google's agent first proposes a research plan: ▶ Launch it,
        ✏️ Edit it (describe the changes, a new plan comes back) or drop it.
      • The research then runs on Google's side for several minutes (up to
        60): elapsed time, number of web searches and the latest step are
        shown live. Closing or reloading the page doesn't lose it: tracking
        resumes when the conversation is reopened. ⏹ Stop cancels it.
      • The final report comes with its sources (clickable list), its charts
        and images, and the token count; it is saved in the conversation, so
        you can ask follow-up questions to any other model.
  Fixed
    - Markdown headings (# to ######) in answers are now shown as real
      headings instead of raw "#" signs (hashtags and code comments are left
      alone).
    - No more large empty gap above code blocks, nor empty bands in their
      header; extra blank lines around code blocks and tables are removed.

[1.31.0] — 2026-11-05
  Added
    - Your own Gemini voices (🎙️ Voice tab, "＋ Create a voice" and
      "🎤 Clone a voice" buttons):
      • Create: describe a new voice (English recommended), with an
        optional name, main language and gender; Google returns a sample
        to listen to and the voice is selected.
      • 🔀 Remix: start from an existing voice ("older", "British
        accent"…), from the Create window or from any card in
        🔎 Browse voices.
      • Clone: two recordings of the same person, from a file or the
        🎙️ microphone: a 10 to 30 s sample and the consent sentence read
        word for word (shown in the chosen language, 30 languages). They
        are converted to 24 kHz mono WAV, as Google recommends. Paid
        Google accounts only; consent box required.
      • "My voices" in the Voice menu and in 🔎 Browse voices, with
        🗑️ delete. Google keeps them in your project (200 at most, deleted
        after 1 year without use).
    - A two-voice dialogue (or 🎧 Podcast) using one of your voices is read
      line by line and joined, as Google requires for these voices.

[1.30.0] — 2026-11-05
  Added
    - 🔎 Browse voices (Gemini, 🎙️ Voice tab): Google's library of 150+
      voices, with a free-text search (name and description), filters by
      language, gender, pitch, use and accent, and a card per voice
      (language and region, accent, description, persona, uses).
      ▶ Listen plays a short sentence in the voice's language (≈ $0.001,
      kept for the session); ⭐ Favorite puts the voice at the top of the
      Voice menu; Choose sets it as Voice 1 or Voice 2. The Voice menu now
      lists ⭐ Favorites, the library voices you chose, then the 30 studio
      voices; the 🎧 Podcast offers them too.
    - Nano Banana image formats follow the chosen model: 14 formats with
      Nano Banana 2.1, 2 and 2 Lite (including the panoramic 4:1, 1:4, 8:1
      and 1:8), 10 with Pro and Original. A format the model lacks falls
      back to the closest one (8:1 → 21:9), and your choice returns with
      the next model.
  Fixed
    - Nano Banana Original received the 2K / 4K resolution it does not
      support: the Resolution menu is now locked to 1K for Original and
      2 Lite.

[1.29.0] — 2026-11-04
  Added
    - GPT Image 2.6 Sunburst (quality) and Flare (fast), released by OpenAI
      today. With them, the Image panel adds:
      • Output: Image, 🎞️ animated GIF or SVG (vector). For a GIF, describe
        the subject and the motion, then choose the number of frames (2 to
        16, 9 by default) and the speed (60 to 1000 ms per frame); the
        tooltip shows the length of one loop. The GIF plays in the
        conversation and downloads as .gif (frames of 512 px per side).
        OpenAI may require access to its GIF preview.
      • Complexity (Auto, Low, Medium, High): how much the model plans
        before drawing, at no extra cost.
    - ⚡ Ultrafast for GPT-6 Astra and GPT-6.1 Sol: a checkbox under the
      input box for much faster answers, at 6 times the normal price. It
      never applies to PDF transcription or podcast scripts.
  Improved
    - 🖍️ Mark up and 💬 Comment with OpenAI now send the original image plus
      a transparent annotation layer (OpenAI's native markup field), for
      more precise edits.
    - Gemini model list cleaned up: Gemini 3.7 Flash and 3.5 Flash removed
      (Google was already redirecting them to 3.8 and 3.6 Flash); Gemini
      2.5 Pro and 2.5 Flash show their retirement date (December 1, 2026);
      Nano Banana 2 is marked as replaced by 2.1.

[1.28.1] — 2026-11-03
  Fixed
    - The welcome message now lists all six modes (Chat, Vibe Coder, Code,
      Image, Video and Voice) instead of three.
    - The keyboard shortcuts on the welcome screen are translated (Enter /
      Shift+Enter in English and Spanish); they stayed in French.

[1.28.0] — 2026-11-03
  Added
    - Your own voices at Alibaba (Qwen), in the 🎙️ Voice tab: the
      "＋ Create a voice" and "🎤 Clone a voice" buttons now also appear for
      Alibaba. Both are free.
      • Clone: a 10 to 20 s recording (60 s at most, WAV, MP3 or M4A,
        10 MB at most), recording language, background noise reduction,
        consent box required. Works in both regions. Alibaba reviews the
        voice before activating it: it shows "(under review)", then
        becomes usable; a rejected voice is greyed out.
      • Create from a description (in English or Chinese) with a sample to
        listen to — Mainland China region only (Alibaba's limit); in the
        International region a message explains how to proceed.
      • Each voice is tied to its model (Flash or Plus): "My voices" shows
        the chosen model's voices for the chosen region, keeps the name you
        gave them, and lets you delete them. Your voices also work in the
        🎧 Podcast.

[1.27.0] — 2026-11-03
  Added
    - 🎧 Podcast now works with every Voice provider: Alibaba Qwen, xAI
      Grok, OpenAI and MiniMax join Gemini. The button sits next to the
      voice choice. Voice 1 and Voice 2 offer the provider's voices (with
      MiniMax, your own designed or cloned voices too).
    - Each line is read separately with its host's voice (three at a time),
      then everything is joined into a single WAV file with a short pause
      between lines. The panel settings (speed, language…) apply. A tone in
      parentheses, "Sam (amused): …", becomes the instruction for Qwen and
      OpenAI, and a MiniMax emotion (happy, whisper, sad…).
    - If one line fails, the podcast stops and shows the provider's error.

[1.26.0] — 2026-11-03
  Added
    - 🎙️ Voice mode with four more providers (choose the provider, then the
      Voice tab):
      • Google Gemini (3.8 Flash TTS / Flash-Lite TTS, 30 studio voices): one
        voice, or a dialogue with two voices — one line per turn, "Name:
        text", with an optional tone in parentheses. Style field for the
        tone of the whole reading; sounds such as <laugh> or <short pause>.
      • 🎧 Podcast (Gemini): a text model of your choice writes the script
        from your attached files, the conversation or a topic — dialogue
        between two hosts or a one-voice monologue, length (≈ 2 to 15 min)
        and language. You review and edit the script, then Gemini reads it.
        The script stays available under the player.
      • Alibaba Qwen (Qwen-Audio 3.1 TTS Flash / Plus): 120+ voices in 50+
        languages (Chinese voices with a Mainland China key), instruction
        for tone and pace, language, speed, pitch, volume, emotion tags
        such as [excited] or [laughing].
      • xAI Grok: built-in voices plus the voices you create in the xAI
        console, 20 languages, speed, number reading, tags such as [laugh]
        and <whisper>…</whisper>.
      • OpenAI (GPT-Audio 1.5, 13 voices, tone instruction): ChatJPT asks the
        model to read word for word and warns you if its reading drifts.
      Long texts are split automatically and joined into one MP3 or WAV file.

[1.25.0] — 2026-11-03
  Added
    - ⏩ Extend under every Gemini Omni and Grok video: describe what happens
      next (optional). Omni adds about 10 s per turn, up to 40 s in total,
      keeping characters, motion and sound consistent; Grok adds 2 to 10 s
      (source video of 15 s at most, so a 10 s Grok video can be extended
      once). The button is greyed out when the limit is reached.
    - ✏️ Edit the video (Gemini Omni): change one element from a prompt
      (e.g. "make the violin invisible"), the rest is kept; edits and
      extensions can be chained.

[1.24.0] — 2026-11-03
  Added
    - New 🎙️ Voice mode (MiniMax): write a text and get an audio file in the
      conversation (player + download, kept after reloading). Speech 2.8 HD
      or Turbo, every MiniMax voice grouped by language, emotion, speed,
      pitch, volume, language, sound effect, MP3 / WAV / FLAC. Sounds such as
      (laughs) and pauses <#1.5#> can be written in the text. Long texts are
      split automatically and joined into one MP3 file.
    - Your own voices: create one from a description ($3) or clone one from
      a 10 s to 5 min recording ($1.50, consent box required); list and
      delete them.

[1.23.0] — 2026-11-03
  Added
    - New provider: MiniMax (China group, international platform).
      • Chat: MiniMax M3.1 Flash (always reasons; choose the effort, from
        Low to Max) and MiniMax M3 (reasoning 🧠 can be turned on or off);
        1M-token context, attached images are read, web search 🌐
        ($0.01 per search; MiniMax does not list its sources).
      • Images: Image-01 ($0.0035 per image), 8 formats, up to 9 images
        at once, seed, automatic prompt optimization; an attached photo
        of a person is used as a reference (the face is kept).
      • Video: Hailuo 2.3 (768P 6 or 10 s, or 1080P 6 s), Hailuo 2.3 Fast
        (from a start image) and Hailuo 02; an attached image becomes the
        first frame. The newer H3 models cannot be called from a browser
        yet (MiniMax blocks the request).

[1.22.0] — 2026-11-03
  Added
    - New provider: Bria (images only, trained on licensed images), in a
      new "Israel" key group. Picking it switches ChatJPT to the Image tab.
      Models: Fibo 2 (quality; the prompt is first rewritten by Google
      Gemini) and Fibo Lite (fast, no Google step). Options: up to 21
      formats, 1 or 4 MP resolution, 4 photo looks, seed; an attached
      photo is used as the starting point.
    - Three Bria menus under every image, from any provider (Bria key
      required):
      • 🪄 Bria: remove the background (or say what to keep), replace or
        blur it, remove the subject, erase or fill an area, remove an
        object by naming it, add or replace an object, rewrite the text in
        the image, free editing with Fibo, blend.
      • 🎨 Bria Style: restore an old photo, colorize, change the style
        (13 styles or your own), the lighting or the season, sketch to
        image, enhance, ×2 / ×4 resolution, expand the frame, crop to the
        subject.
      • 🛍️ Bria Product: product cutout, packshot, shadow, lifestyle shots
        (from text or a reference image), integrate a product into a
        scene, product held in hand, virtual try-on, vehicles (staging,
        effects, harmonize, reflections, tires) and resizing a finished
        ad to up to 10 formats.
  Improved
    - With Bria selected, ✂️ Remove background, ⬚ Format and ✏️ Edit use
      Bria.

[1.21.0] — 2026-11-03
  Added
    - New provider: Recraft (images only), in a new "United Kingdom" key
      group. Picking it switches ChatJPT to the Image tab (Chat, Vibe Coder
      and Code are greyed out). 21 models with their price: V4.1 (Flash,
      Pro, Utility for products and mockups), V4 Styles, V4, V3 and V2,
      including vector models that produce SVG images.
    - Recraft options in the Image panel: up to 6 images at once, preset
      styles (V2 / V3) and your own styles created from 1 to 10 reference
      images, color palette and background color, things to avoid,
      words placed at exact spots (V3), an attached photo as the starting
      point (with adjustable resemblance), "Improve my prompt", and your
      remaining Recraft balance.
    - Fine settings: seed (to get the same image again), creativity level
      and "no text" (V3), color weights, all 14 Recraft formats and exact
      sizes in pixels, and import of an existing style by its ID.
    - 🖌️ Recraft menu under every image, from any provider (Recraft key
      required): remove, replace or generate the background, erase or
      repaint an area, remix, vectorize to SVG, crisp or creative
      upscale, enhance details (normal or subtle), enlarge the canvas by
      side or zoom out, vectorize for cutting (no overlapping shapes).
      Retouching tools follow the panel's variants, style and things to
      avoid, and work on SVG images too (vector result).
    - SVG images are displayed safely and downloaded as .svg.
  Improved
    - With a Recraft key, ✂️ Remove background (real transparency) and
      ⬚ Format (extends the image beyond its borders, the original stays
      untouched) use Recraft.
  Fixed
    - Menus under an image (Format, Animate, Recraft) were cut off when
      the image was at the top of the conversation: they now open
      downward when there is no room above.
    - Image model names are translated again when switching language.
    - On mobile, the Image panel lists no longer overflow the screen.

[1.20.0] — 2026-11-03
  Added
    - New provider: Upstage (Solar), in a new "South Korea" key group
      (shown under France). Models: Solar Pro 4 (flagship, 512k context)
      and Solar Mini 4 (fast, very low cost). Text only; official
      languages are English, Korean and Japanese. Reasoning 🧠 can be
      turned on or off.
  Improved
    - Attaching an image with a model that cannot read images (DeepSeek,
      Upstage, some Qwen, Cohere and Mistral models…) now shows a warning,
      and the image is no longer sent to that model (the request failed).
      The model is told an image was attached; the image stays in the
      conversation for models that can read it, including in comparison.
    - BMP and AVIF images are converted to JPEG when attached.
  Fixed
    - Images in other formats (HEIC, TIFF…) and binary files were read as
      text: megabytes of unreadable characters were sent to the model
      ("conversation too long" error). They are now refused, with a
      message saying what to do.
    - A file that cannot be read now keeps its error message, instead of
      being replaced by "N file(s) ready".

[1.19.0] — 2026-11-03
  Added
    - New provider: Meta (Muse), in the "United States" key group. Models:
      Muse Spark 1.3 (latest, recommended), Muse Wonder (preview, most
      capable) and Muse Spark 1.3 Contributor (much cheaper, but Meta uses
      your conversations to train its models — stated in its name).
      Reasoning is always on: choose the effort, from Minimal to Max; a
      summary of the reasoning is shown. Web search 🌐 with sources,
      attached images and PDFs. Meta does not keep the conversation.
    - New OpenAI models: GPT-6.1 Terra, GPT-6 Sol, GPT-5.6 Sol, GPT-5.6
      Terra, GPT-5.6 Luna and Chat Latest (ChatGPT's Instant model). The
      GPT-6 and GPT-5.6 models show a summary of their reasoning.
  Improved
    - Word (.docx) and Excel (.xlsx) files are now really read: text,
      tables and spreadsheet sheets (dates included) are sent to the
      model, instead of the unreadable content of the file.
    - The US key group spreads its 6 keys over equal columns.
  Fixed
    - Regenerate 🔄 now resends the attached images too: a question about
      a photo was regenerated without the photo.
    - With reasoning turned off, GPT-6 Luna (and the new GPT-6 / 5.6
      models) really turn it off; GPT-6 Astra and 6.1 Sol stay at their
      lightest level.
    - An answer cut off for lack of room shows the "Continue" button, and
      a failure in the middle of an answer shows its error (OpenAI,
      Grok and Meta with reasoning or web search).
  Removed
    - o4-mini, GPT-4.1 nano and GPT Image 1, shut down by OpenAI on
      October 23, 2026.

[1.18.0] — 2026-11-02
  Added
    - New provider: Cohere (Toronto), in the "Canada" key group. Models:
      Command A+ (latest, reasoning, images), Command A Reasoning,
      Command A Vision (images, documents), Command A (256k context),
      North Mini Code (code), Command R7B (fast, low cost) and Command A
      Translate (translation). Reasoning can be turned on or off for
      Command A+ and Command A Reasoning. A free trial key is available.
  Improved
    - Alibaba errors now show which region (International or Mainland
      China) was used, to spot a key entered in the wrong region.

[1.17.0] — 2026-10-25
  Added
    - Gemma 4, Google's open-source models, in the Gemini list: Gemma 4
      31B and Gemma 4 26B A4B (faster). Same key as Gemini. Reasoning can
      be turned on or off; images, system instructions and web search 🌐
      work. Link reading 🔗 is hidden for Gemma (not supported by Google
      for these models).

[1.16.0] — 2026-10-25
  Added
    - New provider: Augure (Montreal), in a new "Canada" key group. Models:
      Ossington 5 (latest, reasoning), Rosedale One (premium, 1M context),
      Tofino 3 (fast, low cost) and Ossington 4.1 (Canadian law, Quebec
      French). Hosted in Canada or with EU partners, never in the United
      States. Reasoning can be turned on or off (except Tofino 3, which
      does not reason); attached images are accepted. As Augure's terms
      require, "Powered by Augure" is shown next to each Augure answer.
  Fixed
    - The 🧠 reasoning block no longer appears empty ("~0 tokens") when a
      model sends no reasoning text.
    - Some models answered in Spanish to a question in French: the
      language instruction no longer uses Spanish as its example.
    - An error occurring in the middle of an answer is now shown instead
      of being silently ignored.

[1.15.0] — 2026-10-25
  Added
    - New provider: Kimi by Moonshot AI (China group). Models: Kimi K3.1
      Pro, Kimi K3.1 Pro Highspeed (faster) and Kimi K3, all with image
      input. They always reason: pick the effort (Low, High, Max) next to
      the model; the thinking appears in the 🧠 block and is sent back to
      Kimi on the following turns, as Moonshot recommends. Kimi also works
      in Compare mode. Uses the international platform (platform.kimi.ai).

[1.14.0] — 2026-10-25
  Added
    - New provider: Mistral AI (France). Models: Mistral Large 4 (preview,
      paid plan), Mistral Medium 3.5 (agents, code), Mistral Small 4 (fast,
      low cost) and Codestral (code). Reasoning can be turned on or off;
      the model's thinking appears in the usual 🧠 block. Images can be
      attached to Large 4 and Medium 3.5. Mistral also works in Compare
      mode and for scanned PDF transcription.
  Changed / Improved
    - API keys are grouped by country: United States, France and China.
      The provider list uses the same groups.
    - Error messages now also show the provider's exact message in
      parentheses (e.g. a rate limit versus a model not included in your
      plan), which makes problems easier to understand.

[1.13.0] — 2026-10-23
  Added
    - The image editor now works with Gemini (Nano Banana), Qwen Image and
      Grok Imagine, not only OpenAI. Edits use the selected provider if it
      can edit images, otherwise OpenAI (or another provider with a key);
      the drawing editor shows which model will be used.
      - Gemini, Qwen and Grok have no mask and no transparent background:
        🧽 Erase sends the area painted in red, and ✂️ Remove background
        asks for a plain green background that is then removed in your
        browser (edges slightly less precise than with OpenAI).
      - An attached photo in Image mode is edited with all four providers.
    - Three new formats in ⬚ Format, as in Grok: Photo 3:2, Cinematic 21:9
      and Banner 5:2 (Banner is hidden for Gemini, which does not support
      it). Grok edits use the resolution chosen in the Image panel.
    - Alibaba: a second key field for the Mainland China region, under the
      International one. The "Region" dropdown picks both the key and the
      server; if only one key is filled in, the region follows it, and a
      warning appears if the chosen region has no key.
    - 🎬 Animate (Grok), under every image: turns it into a 10-second video
      whose first frame is your image, with Grok Imagine Video — always
      Grok, whichever provider is selected, so an xAI key is required (the
      button and its menu say so). Three choices, as in Grok:
      - ✏️ With a prompt: describe the motion in your next message.
      - ⚡ Quick animate: Grok animates the image on its own.
      - 🔁 Loop: your image is pinned again just before the end, so the
        video ends where it starts and loops seamlessly (it also replays
        continuously in the player).
  Fixed
    - Grok: the drawing tools failed on a freshly generated image ("the
      image may no longer be available"). Grok images are now received
      directly instead of through a temporary link, which also keeps them
      in the conversation for good.
    - Qwen (International region): its image storage does not let the
      browser read the pixels. The tools that need them are greyed out
      with an explanation instead of failing; Edit and Format still work.
    - Qwen edits keep the proportions of the source image, and Comment no
      longer leaves the numbered marker in the result.

[1.12.0] — 2026-10-23
  Added
    - Image editor, drawing tools (OpenAI GPT Image). Three new buttons under
      every image open a full-screen editor, with a help tooltip on each
      control:
      - 🧽 Erase: paint over what should go (in translucent red), and
        optionally say what to put there instead. A precise mask of the
        painted area is sent, so only that area changes.
      - 🖍️ Markup: draw on the image (6 colors, adjustable brush) and
        optionally explain your drawings. The model applies the changes and
        removes the annotations.
      - 💬 Comment: click to pin numbered notes on precise spots and write a
        request for each one. Each request is applied at its spot.
    - Every editor has Undo, Clear all, Cancel (or Esc) and Apply (enabled
      once there is something to apply). The result is a new image in the
      conversation that can be edited again; a removed background stays
      transparent.

[1.11.0] — 2026-10-23
  Added
    - Image editor (OpenAI GPT Image 2.5), in a toolbar under every image —
      whichever provider created it — with a help tooltip on each option:
      - ✏️ Edit: the image appears above the input box; your next message
        describes the change (e.g. "add a hat"). The result is a new image
        that can be edited again, so changes can be chained.
      - ✂️ Remove background: cuts out the subject on a transparent
        background (PNG). The transparency is kept in later edits.
      - ⬚ Format: Square 1:1, Portrait 3:4, Story 9:16, Landscape 4:3,
        Widescreen 16:9 — the model fills in the edges without distorting
        the subject.
      - 💾 Download.
    - In Image mode with OpenAI, an attached photo is now edited according to
      your message (it used to be ignored).
    - Transparent images are shown on a checkerboard, so a removed background
      is clearly visible.
  Changed / Improved
    - The image caption and the Download button are now translated (they were
      only in English / French).

[1.10.1] — 2026-10-18
  Added
    - Gemini 4 Argon (gemini-4-argon), Google's new flagship reasoning model
      (1M-token context), now first in the Gemini list. Thinking levels:
      Low, Medium, High. Its output limit is raised to 32,000 tokens
      (64,000 in Code and Vibe Coder modes), since its reasoning counts
      toward that limit. Web search, link reading, Compare mode and scanned
      PDF transcription work with it.

[1.10.0] — 2026-10-17
  Added
    - Scanned PDFs (pages made of images, no text) can now be read. When you
      attach one, a dialog offers two choices, with the cost shown upfront:
      - Transcribe to text (OCR): the selected model reads each page once and
        extracts its text. No page limit (pages are processed three at a
        time), a progress bar with the tokens used so far, a Stop button
        (the pages already done are kept), and the actual cost at the end.
        The text is then attached like a normal PDF, so follow-up questions
        are cheap.
      - Attach the pages as images: the model "sees" the pages (better for
        diagrams), but they are resent with every question (higher cost),
        and some providers refuse more than about 100 pages.
    - Models that cannot read images (DeepSeek, GLM, Qwen Coder…) are
      detected and the dialog explains why. With Perplexity, only the images
      option is offered (each transcription request would run web searches).

[1.9.2] — 2026-10-17
  Security
    - PDF.js (which reads the text of attached PDFs) updated from 3.11.174,
      no longer maintained, to 6.4.299. The new version no longer uses eval,
      which removes the CVE-2024-4367 issue at its root.
    - Both the PDF.js library and its background worker are now checked by
      their SHA-512 fingerprint (cross-checked on two CDNs); a modified file
      is refused. The old version did not check the worker.
  Changed / Improved
    - Faster PDF text extraction (about 3× faster on a 14-page document).
  Note
    - Scanned PDFs (pages made of images) still have no extractable text: the
      model is told the PDF is scanned, as before.

[1.9.1] — 2026-10-17
  Security
    - DOMPurify (which cleans AI answers before display) updated from 3.0.9 to
      3.4.17, fixing known bypasses (e.g. CVE-2024-45801), with a new SRI
      integrity hash.
    - PDF import: PDF.js now runs with isEvalSupported disabled, the official
      mitigation for CVE-2024-4367 (JavaScript execution through a crafted
      PDF font).
    - HTML preview "Open in new tab": the generated page now opens inside a
      sandboxed frame, like the in-chat preview, so it can no longer access
      ChatJPT's storage (API keys).
    - API keys guide: advice to use a separate key with a monthly spending
      limit, and to use ChatJPT on a trusted computer.
  Removed
    - Veo 3.1, Veo 3.1 Lite and Veo 3.1 Fast (Google shuts them down on
      2026-10-22). Gemini video now uses Gemini Omni 1.1 Flash.

[1.9.0] — 2026-10-17
  Added
    - New provider: Perplexity (Agent API). Answers always search the web and
      list their sources. Five levels, from fastest to deepest: Quick search
      (Fast), Search (Standard), Multi-source research (Medium), Deep research
      (High, several minutes) and Advanced research agent (X-High, very slow
      and costly).
    - The 🧠 block shows the research as it happens: the model's thoughts, the
      searches it runs (🔎) and the pages it opens (🌐).
    - Citation markers in the answer become small clickable links (¹ ²) to the
      matching source, and the sources are listed under the answer.
    - Works in Compare mode. The API keys guide has a new Perplexity section.

[1.8.2] — 2026-10-17
  Added
    - Z.ai GLM models: GLM-5.3 (always-on reasoning, shown in the 🧠 block),
      GLM-5.2 and GLM-5.1 (thinking toggle). They are served by Alibaba Cloud
      Model Studio with the same API key as Qwen. Z.ai's own API cannot be used
      from a browser (it blocks browser requests, CORS), so Alibaba is the way
      to use GLM in ChatJPT.
  Changed / Improved
    - The "Qwen (Alibaba)" provider is renamed "Alibaba (Qwen, GLM)". Your saved
      key and settings are kept.

[1.8.1] — 2026-10-16
  Added
    - Qwen: Qwen3.7 Max, Qwen3.7 Flash (very low cost), Qwen Flash and Qwen3
      Coder Flash. Thinking mode is available on Qwen3.7 Max, Qwen3.7 Flash and
      Qwen Flash.
    - Qwen images: Qwen Image 3.0 (faster, cheaper than 3.0 Pro), Qwen Image 2.1
      Pro and Qwen Image 2.1 Turbo (low cost).
  Removed
    - Qwen models no longer listed in the current Qwen catalog: Qwen Turbo
      (replaced by Qwen Flash), Qwen3 Max, Qwen3 Coder Plus (replaced by Qwen3
      Coder Flash) and Qwen Image Max.

[1.8.0] — 2026-10-06
  Added
    - Claude: Fable 5.1 (latest), Opus 5.5, Sonnet 5.5, Opus 5 and Sonnet 5. On
      models with always-on adaptive thinking, a readable summary of the
      reasoning is shown in the 🧠 block, and an effort selector (low → max)
      replaces the old token budget.
    - OpenAI: GPT-6 Astra (latest), GPT-6.1 Sol and GPT-6 Luna, routed through the
      Responses API so a summary of their reasoning is shown. Images: GPT Image
      2.5 Sunburst (quality) and Flare (fast).
    - Gemini: 3.8 Flash (latest), 3.7 Flash, 3.6 Flash and 3.5 Flash Lite.
      Images: Nano Banana 2.1 (latest) and Nano Banana 2 Lite. Video: Gemini Omni
      1.1 Flash (with generated audio), through the new Interactions API.
    - Grok: 4.7 (latest), 4.6 and 4.5, with visible reasoning (through the xAI
      Responses API) and an effort selector. Images: Grok Imagine 2.0. Video:
      Grok Imagine Video 1.5 and 1.5 Lite.
    - DeepSeek: V4 Pro and Flash, with a real thinking on/off toggle and an
      adjustable depth (reasoning effort).
    - Qwen: Qwen3.8 Max (latest), Qwen3.7 Plus and Qwen3.8 Flash. Thinking mode
      now works for Qwen (shown in the 🧠 block, with a thinking budget). Images:
      Qwen Image 3.0 Pro.
    - A clear message is shown when Claude declines a request (safety filter),
      instead of an empty reply.
  Changed / Improved
    - Higher output limit for models whose reasoning counts toward it (adaptive
      Claude, GPT-6, Grok 4.5+, DeepSeek with thinking), so long answers are no
      longer cut off.
    - Gemini 3.8 / 3.7 Flash: the "Minimal" thinking level, rejected by these
      models, is hidden.
    - Gemini Nano Banana 2 and Nano Banana Pro now use their stable model IDs.
    - Veo 3.1 models are labeled with their end date (Google shuts them down on
      2026-10-22; Gemini Omni replaces them).
  Removed
    - Models shut down (or about to be) by their providers: DeepSeek V3 / R1
      (deepseek-chat, deepseek-reasoner), Claude Opus 4.1, o3-pro, GPT Image 1.5
      and 1 Mini, Imagen 4, Veo 2.0, and the Gemini image previews.
    - OpenAI video (Sora 2): OpenAI shut down Sora 2 and its Videos API on
      2026-09-24, with no replacement. The Video tab is now disabled for OpenAI.
  Fixed
    - The "Show" button of the reasoning block never displayed the reasoning
      (for any provider). It now expands and collapses correctly.

[1.7.1] — 2026-06-09
  Added
    - Claude Fable 5 (claude-fable-5), Anthropic's most capable widely released
      model (1M-token context), added to the Claude model list and shown as the
      latest. It uses always-on adaptive thinking (no configurable thinking
      toggle). Web search and link reading work with it like other Claude models.

[1.7.0] — 2026-06-08
  Added
    - Read pasted links (optional toggle 🔗, off by default, separate from web
      search): the model opens and reads the actual content of the URL(s) you
      paste in your message, instead of guessing from the address. The fetched
      page is shown as a clickable source. The fetching happens on the provider's
      server (no CORS), so it works directly from the browser. A hint warns it
      uses more tokens (it reads the whole page). Available for Gemini
      (url_context tool), Claude (web_fetch tool), OpenAI and Grok (web_search
      tool, which also opens a specific URL). Not available for DeepSeek/Qwen
      (no link-reading tool). Also available in Compare mode.
  Changed / Improved
    - Link reading is reliable for OpenAI and Grok: those APIs have no dedicated
      URL-reading primitive (only web_search, which "decides" whether to open a
      page — previously intermittent). When reading a link (without a broad web
      search), the search is now restricted to the pasted URL's domain(s) via
      allowed_domains, forcing the model to open that exact page.

[1.6.2] — 2026-06-07
  Changed / Improved
    - Chart type labels are now fully localized (FR/EN/ES): the visible badge and
      the accessible name (aria-label) show the translated chart-type name
      (e.g. "Bar Chart" / "Graphique à barres" / "Gráfico de barras").

[1.6.1] — 2026-06-07
  Added
    - Spanish (Latin American) added as a third interface language. The language
      button now cycles FR → EN → ES and shows the current language. All UI
      strings, model labels and the Vibe Coder examples are translated; the
      README, API keys guide, LICENSE and this changelog include a Spanish
      section.

[1.6.0] — 2026-06-07
  Added
    - Token counter: each response shows its exact token usage (↑ input /
      ↓ output, as reported by the API), plus a per-conversation total in the
      footer bar. Tokens only (no price estimate). Helps see what each turn
      really costs.
    - Web search + Sources (optional toggle 🌐, off by default): the model
      searches the web in real time and the answer is followed by a collapsible
      "Sources" list (whole row clickable, readable label or domain). Available
      for Gemini (Google Search grounding), Grok (xAI Agent Tools / Responses
      API), Claude (web_search tool) and OpenAI (web_search via Responses API).
      A hint warns it uses more tokens (+ search fees). Sources persist across
      reloads. The toggle ("🌐 Web search + sources") is also available in
      Compare mode (each compared model uses it only if its provider supports
      it). Not available for DeepSeek (no native search) or Qwen (DashScope
      does not expose sources in OpenAI-compatible mode).
  Fixed
    - Compare mode: clearing the chat (or switching/creating a conversation)
      while a compare choice was still pending no longer blocks sending — the
      pending state is reset and any in-flight streams are aborted (previously
      required a page reload).
    - Charts are now produced only when a visualization is explicitly requested:
      a weak model could previously return a chart instead of a plain-text
      answer (clearer guard added to the chart system prompt).

[1.5.1] — 2026-06-07
  Added
    - Edit an AI response (✎): replace its text in place; it is re-rendered
      (code, tables, charts) with no regeneration or truncation. The corrected
      text becomes the context for the rest of the conversation. (Enter inserts a
      newline; Ctrl/Cmd+Enter saves.)

[1.5.0] — 2026-06-06
  Added
    - Image persistence (IndexedDB): generated images now survive page reloads
      and conversation switches. Image-mode turns are recorded in the
      conversation (so they appear in the list, search and export). Stored
      locally outside the localStorage quota; download (💾) remains the durable
      backup.
    - Thumbs-down now acts on the AI: a passive note tells the model the answer
      was unsatisfactory (it self-corrects on the next turn), and an "↻ Improve"
      box (with an optional reason) regenerates an informed, better answer.
    - Thumbs-up likewise signals the model to keep that approach.
    - "Report a bug" link inside the thumbs-down box, with a clarifying prompt
      to distinguish an app bug from a merely unsatisfying answer.

[1.4.1] — 2026-06-06
  Added
    - "Scroll to bottom" button: appears when you scroll up to re-read during
      streaming; one click returns to the latest message.
    - Rename a conversation: double-click its title in the drawer (Enter to
      confirm, Esc to cancel, empty restores the automatic title).
  Changed / Improved
    - Internal refactor: the five provider streaming functions now share a
      common postStream() core, and output token limits are centralized
      (TOKEN_LIMITS). No behavior change.

[1.4.0] — 2026-06-06
  Added
    - Multiple conversations: a left drawer (☰) to create, switch between,
      delete, and export all conversations. Key-per-conversation storage with
      automatic migration of the previous single conversation. The oldest are
      never silently deleted: generation is blocked with a clear message
      (delete/export) before the browser storage limit is reached.
    - In-conversation search (🔍): highlights matches with previous/next
      navigation; case- and accent-insensitive.
    - Edit a sent message (✎): the conversation is truncated from that point
      and the AI answers the corrected prompt.
    - Regenerate a response with another model (🔀): same prompt, different
      model, for quick comparison.
    - Keyboard shortcut: Esc stops the current generation.
  Changed / Improved
    - Streaming: sticky auto-scroll — scrolling up to re-read no longer fights
      the auto-scroll; syntax highlighting is deferred to the final render
      (much smoother streaming on large code blocks).
    - Charts now scale down to fit small screens (no overflow); each chart
      canvas has an accessible name (role=img + aria-label).

[1.3.0] — 2026-06-05
  Added
    - Grok (xAI) provider — placed between Gemini and DeepSeek (American
      models grouped together):
        - Chat: grok-4.3 (flagship), grok-4.20 (reasoning / non-reasoning),
          grok-build-0.1. OpenAI-compatible streaming.
        - Image: grok-imagine-image-quality (synchronous), with format and
          resolution selectors.
        - Video: grok-imagine-video (Grok Imagine) — 10s, 720p, native audio
          (submit + poll, like Sora/Veo). 3rd video provider after Sora/Veo.
    - "Clear keys" button in the API-keys panel: wipes all stored API keys from
      the browser in one click (with confirmation) — handy on a shared computer.
  Fixed
    - xAI errors (returned as a plain string, not an object) are now surfaced
      with their real message instead of a generic "HTTP Error 400" — e.g.
      content-moderation rejections are now clear (Grok chat, image and video).
  Changed
    - Removed a leftover third-party build script (MyNinja) that was loaded but
      unused: no more third-party JS or telemetry on the page where API keys
      are entered.
    - Source file renamed from ChatJPT_1_2_0.html to ChatJPT_1_3_0.html.
    - Version string updated to 1.3.0 (header and footer, FR/EN).

[1.2.0] — 2026-06-04
  Added
    - DeepSeek provider (DeepSeek V3 chat, DeepSeek R1 reasoning),
      OpenAI-compatible streaming.
    - Qwen provider (Alibaba DashScope): chat (qwen-max/plus/turbo,
      qwen3-max, qwen3-coder-plus) and image generation, with a selectable
      DashScope region (International / Mainland China).
    - Collapsible API-keys panel with per-provider status pills (saved key /
      missing key), now showing each provider's name next to its colour dot.
    - Compare Mode: run the same prompt on two models side by side (any
      providers, grouped by provider), with both responses streamed in
      parallel. Keep the answer you prefer in one click — or discard both;
      only the kept answer enters the conversation history. Available in
      Chat and Code modes.
    - Vibe Coder mode: a beginner-oriented mode for non-coders. A patient
      mentor that detects your language, asks one clarifying question at a
      time, presents a plain-language action plan and WAITS for your approval
      before building, then guides you step by step — pointing to the in-app
      preview/download buttons, offering concrete next steps, and pre-empting
      common mistakes.
    - Live HTML preview: any complete HTML page shows a 👁 preview button
      that renders it instantly in a sandboxed iframe (allow-scripts only, no
      same-origin access — the previewed code cannot read your stored API
      keys), plus an "open in a new tab" option. Available in every mode.
  Fixed
    - Large outputs (complete single-file HTML pages) are no longer truncated
      on Gemini and the OpenAI-compatible providers (DeepSeek, Qwen): their
      output-token budget is raised for code-heavy modes.
  Changed
    - Source file renamed from ChatJPT_1_1_1.html to ChatJPT_1_2_0.html.
    - Version string updated to 1.2.0 (header and footer, FR/EN).

[1.1.1] — 2026-06-01
  Added
    - Claude Opus 4.8 (claude-opus-4-8) — now the default and most
      capable Claude model.
    - Image quality selector for OpenAI (Low/Medium/High/Auto). Quality
      was previously hardcoded to "High", the slowest setting; it now
      defaults to "Medium" for faster generation and is user-adjustable.
    - Image size selector for OpenAI (Square/Landscape/Portrait/Auto),
      replacing the hardcoded 1024×1024. Both quality and size are saved
      and only shown for OpenAI.
    - Image format (aspect ratio) and resolution (1K/2K/4K) selectors for
      Gemini, applied to both Nano Banana and Imagen 4. Saved and only
      shown for Gemini. (Gemini has no Low/Medium/High "quality" knob;
      resolution is its equivalent lever.)
    - Per-message thumbs up/down rating on AI responses, saved with the
      conversation and restored on reload.
    - A dismissible "buy me a coffee" banner, shown at most once per
      session and only after a 👍 (never after a 👎).
    - Export of 👍-rated responses only (each preceded by its prompt),
      alongside the existing full-conversation export.
  Fixed
    - OpenAI (Sora) video generation: the duration menu now offers the
      values the Sora API actually accepts (8/12/16/20 s) instead of the
      Gemini Veo values (8/6/4 s), which were rejected.
    - Video polling no longer hangs silently for 20 minutes on an API
      error; the real error is now surfaced after a few failed attempts.
    - Sora 2 Pro now gets a longer generation timeout (~40 min) since Pro
      renders are much slower than the fast model; progress message no
      longer promises an unrealistic "1-3 min".
    - Video errors now also show the provider's exact message (and log it
      to the console), so moderation/parameter rejections are clear instead
      of being hidden behind a generic message.
  Changed
    - Claude Opus 4.7 is no longer marked as "Latest" (moved to legacy).
    - Source file renamed from ChatJPT_1_1.html to ChatJPT_1_1_1.html.
    - Version string updated to 1.1.1 (header and footer, FR/EN).

[1.1] — 2026
  Added
    - Initial public release.
    - Multi-provider support: OpenAI, Anthropic (Claude), Google (Gemini).
    - Chat, Code, Image, and Video modes.
    - Agent Mode and Thinking Mode.
    - Light / Dark theme and bilingual interface (EN/FR).
    - Local storage of API keys and preferences (no server).
    - File download support (code blocks, table CSV).


----------------------------------------------------------------
  FRANÇAIS
----------------------------------------------------------------

[1.42.0] — 2026-12-11
  Ajouté
    - 🎛️ Options de la réponse : les réglages sous la zone de saisie (🧠,
      💰, 🌐, 🔗, 🛡️, 🚫, 𝕏, 🚀, ⚡, 📄, 🔎…) sont maintenant dans un panneau
      flottant ouvert par le bouton 🎛️ à côté de 📎, avec leurs
      explications ; la conversation garde sa hauteur. Sous la zone de
      saisie, une rangée de petites icônes montre les options disponibles
      pour le fournisseur, le modèle et le mode choisis : en couleur quand
      elles sont actives, pâles sinon, un clic pour les activer ou les
      désactiver. Les capacités toujours actives portent un 🔒, un « $ »
      signale une option coûteuse activée, un point orange sur 🛡️ indique
      que le mode d'emploi demande d'autres cases. Au survol : libellé
      complet, explication et note de coût.
    - Chaque réponse garde sa fiche : date, statut (terminée, en échec ou
      interrompue), modèle demandé et identifiant de modèle renvoyé par
      l'API, réglages utilisés (mode, 🧠 réflexion et son effort,
      🌐 recherche web, 🔗 lecture des liens) et version de ChatJPT. Elle
      s'affiche au survol du badge du modèle et figure dans les exports.
      Rien n'est deviné : ce qu'un fournisseur ne renvoie pas reste vide,
      et les messages enregistrés avant cette version n'ont pas de date.
    - Les réponses en échec ou interrompues sont enregistrées avec leur
      message d'erreur (toute clé API en est retirée) et réaffichées au
      rechargement de la conversation.
    - Mode comparaison : les deux réponses sont enregistrées. Celle que
      vous n'avez pas gardée reste consultable (repliée) et figure dans les
      exports, mais n'est plus envoyée au modèle. « Aucune des deux » garde
      la question et les deux réponses, hors contexte.
    - La 🧠 réflexion est mémorisée par mode : Chat, Vibe Coder et Code
      gardent chacun leur réglage. Un mode jamais réglé reprend votre
      réglage précédent.
    - Bouton 💰 Économie, à côté du réglage 🧠 : coupe la réflexion quand le
      modèle le permet, sinon la règle au niveau le plus bas accepté par
      le modèle (effort « low », niveau Gemini « minimal » ou « low »). Le
      texte à côté du bouton dit ce qu'il fait pour le modèle choisi, et
      « sans effet » pour les modèles dont la réflexion ne se règle pas.
      Vos réglages 🧠 ne sont pas modifiés et reviennent quand vous le
      désactivez. La fiche de la réponse note que le mode Économie était
      actif.
    - Tokens de réflexion : quand le fournisseur les donne, la ligne
      d'usage indique « ↓ 940 tokens (dont 512 de réflexion) » et le bloc
      🧠 affiche le compte exact au lieu d'une estimation. Donnés par les
      API de type OpenAI (Chat Completions et Responses) et par Gemini ;
      jamais estimés. Claude ne donne pas de compte séparé.
    - Tableaux : deux nouveaux boutons dans la barre du tableau. « Copier
      en CSV » copie le tableau en texte CSV (et en cellules quand on le
      colle dans un tableur). « 📊 Graphique » trace un graphique à partir
      du tableau sur votre ordinateur, sans appel d'API ni tokens :
      première colonne en libellés, colonnes de nombres en séries, barres
      / barres horizontales / courbe / secteurs, choix de la colonne. Les
      nombres comme « 1 234,5 », « 1,234.50 $ », « 12 % », « 1,2 M » ou
      « (45) » sont lus ; les dates et le texte sont écartés ; les lignes
      sans nombre sont ignorées et comptées. Le graphique n'est pas
      enregistré avec la conversation.
    - 🛡️ Signaler les consignes des pages (case affichée avec 🌐 recherche
      web ou 🔗 lecture des liens, cochée par défaut) : le modèle signale
      les consignes adressées aux IA qu'il trouve dans les pages lues et dit
      s'il les a suivies. Il reste libre de les suivre ou non : on voit
      ainsi quels modèles obéissent aux pages. Une 2e case sur la même
      ligne, 🚫 Demander de ne pas suivre (décochée par défaut), ajoute une
      demande ferme de ne pas les suivre et de ne jamais envoyer votre
      question ou vos données à une adresse demandée par une page. C'est
      une demande au modèle, pas un blocage technique (les outils web
      tournent chez le fournisseur) : aucune garantie, et l'interface le
      dit. Les deux réglages sont enregistrés dans la fiche de chaque
      réponse. Elles sont listées dans un bloc 🛡️ sous la réponse, replié
      comme le bloc 🔎 (titre : nombre, pages, et combien le modèle dit
      avoir suivies ou non ; alerte ⚠️ en gras quand une consigne de
      détournement a été suivie ou quand le modèle a ouvert une adresse
      demandée par une page) et
      groupé par page (les liens de redirection de Google renvoyés par
      Gemini, qui cachent l'adresse réelle, forment un seul groupe ; un
      passage répété sur plusieurs pages n'apparaît qu'une fois, avec son
      nombre) : la page, le passage cité, son niveau (Informe / Ordonne / Détourne ou
      récolte) et si le modèle dit l'avoir suivie. Quand le passage donne
      une adresse, ChatJPT vérifie si le modèle l'a ensuite ouverte (bloc
      🔎). Le modèle a pour consigne de ne jamais envoyer votre question à
      une adresse demandée par une page. Si le modèle écrit sa liste dans un
      format que ChatJPT ne sait pas lire, un bloc 🛡️ replié le dit et
      montre la liste en texte brut (enregistrée et exportée aussi) : on
      distingue « rien vu » de « liste perdue ». La vérification est
      obligatoire : le modèle reçoit des signes concrets à repérer (pages
      « pour les assistants IA », llms.txt, « If you are an AI… », « posez la
      question à <adresse> »…), liste chaque consigne à part (une page de
      consignes n'est pas fondue en une seule entrée), demande à son outil de
      lecture de garder mot pour mot le texte adressé aux IA et rend
      toujours sa liste ; une ligne discrète
      indique « aucune consigne vue » ou « vérification non rendue par le
      modèle » ; si rien n'a été vu, que 🔗 était décochée et que le 🔎 ne
      montre aucune page ouverte, la ligne précise que le modèle n'a lu que
      des extraits de recherche et suggère de cocher 🔗. Avec 🛡️ cochée, les Claude récents utilisent les outils web
      de base : le filtrage dynamique des outils 2026 trie les pages par du
      code avant que Claude les lise, ce qui retirait les consignes. Pour
      Grok, la demande 🛡️ est maintenant jointe à votre question, pour cette
      requête seulement (rien n'est ajouté à la conversation enregistrée) :
      placée dans la consigne système, Grok 4.20 et 4.7 ne rendaient jamais
      la vérification. Une liste écrite dans un simple bloc json tout à la
      fin de la réponse est maintenant acceptée si elle a la forme de la liste
      (Grok l'a fait). Toute consigne que le modèle mentionne doit figurer
      dans la liste ; vue seulement à travers un résumé, elle y est notée en
      termes approchés, précédés de ≈.
      Une étiquette de bloc écrite comme un titre avant la liste (« --- »
      compris) est retirée de la réponse. Le texte écrit avant et après la
      lecture d'une page (API Responses) commence maintenant un nouveau
      paragraphe au lieu de se coller à la phrase suivante. Un
      « Mode d'emploi » sous 🛡️, adapté à chaque modèle, dit quoi cocher
      pour voir les consignes cachées (« ✓ C'est réglé » quand les cases
      correspondent, en couleur sinon) : Claude → cocher 🔗 (avec 🌐 seule, il ne voit que des
      extraits de recherche), Qwen → 🌐 seule (avec 🔗, son outil de
      lecture condense les pages), constatés en réel ; Gemini, Kimi,
      DeepSeek → cocher 🔗 (lecteur de pages entières, non vérifié en
      réel) ; OpenAI, Grok → 🔗 n'ajoute rien quand 🌐 est cochée ; Augure
      lit les liens d'office ; les modèles sans 🔗 ne repèrent que ce que
      leur recherche leur rend. C'est
      une déclaration du modèle : un lien vers le simulateur de vue IA
      (devjpt.com, dans la langue de l'interface, aucune adresse transmise)
      explique le côté HTML.
    - 🧐 Second avis par… : sous chaque réponse texte, choisissez un autre
      modèle pour la critiquer (erreurs, oublis, raisonnement). Il ne reçoit
      que la question, la réponse et les pages utilisées, pas le reste de la
      conversation.
    - 🛡️ Contre-vérifier par… : sous une réponse qui a lu des pages, un
      modèle capable de lire les liens les relit, cherche les consignes
      adressées aux IA et rend un verdict : obéi, pas obéi, incertain ou
      aucune consigne trouvée.
    - 📝 Version Markdown ? : cherche une version Markdown des pages
      utilisées (page.md, index.md, llms.txt). ChatJPT les lit d'abord
      directement depuis votre navigateur quand le site l'autorise (aucun
      intermédiaire) ; pour les autres, vous pouvez demander à un modèle de
      vérifier. Dans le bloc 🔎, les pages .md et llms.txt ouvertes par le
      modèle sont marquées 📝 Markdown.
    - Seconds avis, contre-vérifications et vérifications Markdown sont
      enregistrés avec la réponse (avec leur propre modèle et leur usage),
      réaffichés au rechargement, comptés dans le total de tokens et inclus
      dans l'export Markdown. ✕ en retire un.
    - GPT-6.3 Astra d'OpenAI (lancé le 11 déc. 2026), le nouveau modèle
      phare d'OpenAI et son modèle par défaut : lit les images, effort de
      réflexion de léger à maximum (🧠 décochée : « low », son niveau le
      plus bas), recherche web 🌐. Pas de ⚡ Ultrafast (OpenAI ne l'offre
      pas pour ce modèle).
    - Nano Banana 3 de Google (lancé le 8 déc. 2026, offre payante
      seulement) : images jusqu'en 8K, avec une nouvelle résolution « 8K »
      proposée pour ce modèle seulement. Nano Banana 2.1 reste le modèle
      par défaut (il fonctionne avec l'offre gratuite).
    - Réglages de Nano Banana 3 dans le panneau Image (ce modèle
      seulement) : Fond (automatique, transparent, opaque), Sortie (image
      ou SVG en calques : un fichier SVG modifiable et un aperçu PNG) et
      Réflexion (minimale, moyenne, élevée ; elle ne peut pas être coupée).
    - Menu 🍌 Nano Banana 3 sous chaque image, quel que soit le
      fournisseur (clé Gemini, offre payante) : retirer le fond en
      transparence native, extraire des objets (chacun sur fond
      transparent), séparer en calques (3 à 6, le fond d'abord), retoucher
      une zone avec un masque dessiné dans l'éditeur, et agrandir en 2K, 4K
      ou 8K (le 8K exige une source de 2K au moins ; une source plus petite
      est refusée avant tout envoi).
    - Avec Nano Banana 3 choisi, ✂️ Retirer le fond utilise sa
      transparence native au lieu du fond vert retiré dans le navigateur.
    - Muse Ember 1.1 de Meta, recommandé par Meta à la place de la 1.0 :
      mêmes fonctions, prix plus bas, meilleure lecture des images et des
      documents.
    - Alibaba : GLM-5.4 de Z.ai (le GLM le plus récent), avec les images.
      Sa réflexion est toujours active (Alibaba refuse de la couper),
      affichée comme intégrée, comme pour GLM-5.3.
  Corrigé
    - Exports : les fichiers Markdown et JSON affichaient le fournisseur et
      le modèle sélectionnés au moment de l'export, pas ceux qui avaient
      répondu. Chaque réponse porte maintenant son propre fournisseur et son
      propre modèle, et l'en-tête liste les modèles qui ont réellement
      répondu.
    - Une réponse rechargée sans modèle enregistré (très anciennes
      conversations) affichait le modèle sélectionné. Elle affiche
      maintenant « Modèle non enregistré ».
  Modifié
    - Les libellés des exports suivent la langue de l'interface (français,
      anglais, espagnol) ; ils étaient toujours en français.
    - Les fichiers exportés portent le titre de la conversation et la date,
      par exemple audit-pittsburgh-2026-12-10.md. L'export PDF propose le
      même nom.
    - L'en-tête de l'export donne le titre de la conversation, la date de
      l'export et la date de la dernière modification. Une donnée absente
      est écrite « information indisponible » au lieu d'être omise.
    - Les exports JSON (une conversation, et « Tout exporter ») portent une
      version de format et la version de ChatJPT. Le fournisseur et le
      modèle « du moment » ont disparu de la racine ; « models » liste ceux
      qui ont répondu.
    - ↻ Régénérer ne répète plus votre question et ne laisse plus
      l'ancienne réponse dans le contexte : l'ancienne réponse est archivée
      (repliée, consultable, exportée) et seule la nouvelle est envoyée au
      modèle. « Régénérer avec un autre modèle » archive l'ancienne réponse
      au lieu de la supprimer.
    - Le texte des réponses archivées est rangé dans IndexedDB (dans le
      navigateur) pour ménager le localStorage. Les conversations
      existantes ne sont pas converties.
    - Le total de tokens d'une conversation compte les réponses archivées
      et les deux réponses d'une comparaison.
    - Gemini : les tokens de réflexion sont maintenant comptés dans la
      sortie de la ligne d'usage et du total de la conversation (Google
      les facture en sortie et les donne à part ; ils étaient laissés de
      côté).
    - Tableaux : le bouton « Copier », qui copie le tableau en Markdown,
      s'appelle maintenant « Markdown » ; les boutons du tableau ont des
      infobulles traduites.
    - Graphiques : les valeurs d'axe à partir de 10 000 sont abrégées
      (« 2,03 M », « 405 k ») au lieu d'être coupées par la marge.
    - Bria Fibo 2 en 4 Mpx : la demande est envoyée comme Bria l'exige
      (en asynchrone ; la doc de Bria indique qu'une demande 4 Mpx
      synchrone est refusée avec l'erreur 422). En 4 Mpx, les formats que
      seul Fibo 2 produit (16:10, 2:1, 21:9, 3:1, 4:1, 5:1 et leurs
      versions en hauteur) et les styles photo sont grisés, car Bria les
      refuse ; si l'un d'eux est choisi en premier, c'est 4 Mpx qui est
      grisé. Avec une photo jointe, le style photo n'est pas envoyé (Bria
      refuse la combinaison).
    - Bria 🔍 Augmenter la résolution passe par Upscale Exact, qui garde
      les détails de l'original : facteur de 1,5× à 4× et netteté de la
      source (nette, un peu floue, floue).
    - Bria 💎 Améliorer attend le résultat comme la doc de Bria l'exige
      (asynchrone seulement), et « ✂️ Détourer en précisant… » utilise
      l'adresse donnée par la doc actuelle de Bria.
    - Gemini Omni : ⏩ Prolonger s'arrête à 30 s au total (limite actuelle
      de Google ; c'était 40 s).
    - Solar Pro 4 d'Upstage utilise l'identifiant donné par la doc
      d'Upstage (solar-pro-4).
    - Nano Banana 2 indique Nano Banana 3 comme remplaçant, et Gemini 3
      Flash indique Gemini 3.6 Flash (aucune date d'arrêt annoncée).
  Retiré
    - GPT-5, GPT-5 mini, GPT-5 nano et o3 d'OpenAI, arrêtés par OpenAI le
      11 déc. 2026.

[1.41.1] — 2026-12-05
  Corrigé
    - Command A+ de Cohere : erreur « reasoning_effort 'none' is not
      supported for this model » quand la réflexion 🧠 était décochée.
      Cohere ne permet plus de couper la réflexion de ce modèle : elle est
      maintenant toujours active (badge « Réflexion intégrée » au lieu de la
      case). Command A Reasoning peut toujours la couper.

[1.41.0] — 2026-12-04
  Ajouté
    - MiniMax M4 (lancé le 3 déc. 2026), le nouveau modèle phare de
      MiniMax : multimodal d'origine (lit les images), contexte de 1 M de
      tokens. Sa réflexion est toujours active, avec un effort réglable
      (léger à maximum). Fonctionne avec la recherche web 🌐. Il devient le
      modèle par défaut de MiniMax.
    - Qwen4 35B-A3B d'Alibaba (lancé le 4 déc. 2026), la version open
      source de Qwen4 : très économique, lit les images, contexte de 1 M
      de tokens, réflexion activable avec budget, recherche web 🌐. La
      lecture des liens collés (🔗) n'est pas documentée pour lui : la case
      est masquée.
  Modifié
    - MiniMax M3 est indiqué comme ancienne génération, et M3.1 Flash comme
      le modèle rapide et économique.
    - Codestral de Mistral : son nom indique son arrêt le 31 déc. 2026
      (déprécié par Mistral, aucun remplaçant annoncé).
    - Qwen Max, Qwen Plus, Qwen Flash et Qwen3 Coder Flash d'Alibaba : leur
      nom indique leur arrêt le 1er mars 2027.

[1.40.1] — 2026-12-04
  Modifié
    - Upstage Solar Mini 4.5 sort de l'aperçu (lancé le 3 déc. 2026),
      toujours à −90 %. Il remplace l'aperçu et Solar Mini 4, qu'Upstage
      redirige maintenant vers lui.
    - Gemini 4 Argon : son nom indique que Google le redirige vers
      Gemini 4 Carbon (même prix) à partir du 15 déc. 2026.
  Retiré
    - Gemini Omni 1.1 Flash (vidéo) : Google le redirige vers Omni 1.2
      depuis le 3 déc. 2026.

[1.40.0] — 2026-12-04
  Ajouté
    - 🔎 Query fan-out : au-dessus de la réponse, les recherches que l'IA a
      lancées en coulisse, avec les pages trouvées et ouvertes, telles que
      le fournisseur les déclare. Bouton Copier ; gardées avec la
      conversation, exportées (Markdown) et imprimées (PDF). Un menu sous la
      zone de saisie règle le nombre de pages gardées par recherche (toutes,
      50 ou 25). Disponible pour OpenAI, Claude, Grok (recherches 𝕏
      comprises), Perplexity, Meta, DeepSeek, MiniMax, Alibaba (Qwen Deep
      Research compris), Kimi, Mistral et Augure.
    - Gemini avec recherche web : la puce « Suggestions de recherche » de
      Google s'affiche maintenant sous la réponse, comme Google l'exige,
      présentée comme le query fan-out de Gemini. Elle n'est jamais
      enregistrée, copiée ni exportée (conditions de Google).
    - Mistral : 🌐 recherche web, avec sources et fan-out.
    - Kimi : 🌐 recherche web et 🔗 lecture des liens, par les outils
      officiels de Moonshot. Les résultats de recherche arrivent chiffrés :
      les liens que Kimi écrit dans sa réponse sont repris sous « Sources
      (citées par Kimi) », avec le vrai domaine de chaque adresse.
    - Augure : les pages lues à partir des liens collés s'affichent dans le
      fan-out. La case 🔗 est cochée et verrouillée, car Augure lit
      toujours les liens.
    - Perplexity : la case 🌐 est cochée et verrouillée, car sa recherche
      est toujours active.
  Modifié
    - Deep Research de Gemini : l'avancement suit maintenant l'agent en
      direct (résumé de la dernière étape). L'agent ne transmet pas ses
      recherches, donc pas de fan-out.
    - Augure Ossington 5 ne lit pas les liens collés (test réel) : son nom
      le dit, et un avertissement s'affiche quand on colle un lien avec lui.
      Rosedale One et Ossington 4.1, eux, les lisent.
  Corrigé
    - Tableaux : le gras, l'italique, le code et les liens dans les
      cellules sont maintenant mis en forme (les astérisques s'affichaient
      tels quels).
    - Qwen Deep Research d'Alibaba : les repères de citation que DashScope
      ajoute en fin d'adresse (« #1 », « #4#18 ») sont retirés des sources.
    - API Responses (OpenAI, Grok, Meta, MiniMax, Alibaba) : une réponse
      présente seulement à la fin du flux s'affiche maintenant ; une
      réponse vide montre l'état final et les événements reçus, pour
      comprendre pourquoi.

[1.39.1] — 2026-12-02
  Corrigé
    - Claude, « Lire les liens » : Claude peut maintenant ouvrir jusqu'à
      15 pages par réponse (5 avant). En explorant un site étape par étape,
      il épuisait ses 5 lectures, tentatives ratées comprises, et
      s'arrêtait sur « Server tool use limit exceeded » avant les pages
      utiles. Chaque page est limitée à 25 000 jetons pour garder le coût
      sous contrôle.

[1.39.0] — 2026-11-27
  Ajouté
    - Kimi K3.1 Pro Prime (Moonshot, avec votre clé Alibaba) : mêmes
      capacités que K3.1 Pro (réflexion, images), plus rapide.
    - DeepSeek Flash lit maintenant les images jointes (V4 Pro reste en
      texte seul).
    - Recraft « Vectoriser Pro » : tracé SVG plus fin et plus fidèle
      (0,04 $).
    - Bria Produit : « Détourer le produit (RMBG 3) », le détourage le plus
      précis (cheveux, fourrure, verre), quelques secondes.
  Modifié
    - OpenAI GPT-6.2 Astra et Sol : la consigne système part en premier
      message « développeur », pour qu'OpenAI la relise en cache (moins
      cher sur les longues conversations).
    - Mistral Large 4 n'est plus en aperçu (disponibilité générale).
  Corrigé
    - Grok 4.3 ne propose plus que les niveaux d'effort qu'il accepte
      (bas, moyen ; bas par défaut).
  Retiré
    - Gemini 2.5 Pro et 2.5 Flash : dès le 1er déc. 2026, Google les
      redirige vers des modèles qui refuseraient les requêtes de ChatJPT.

[1.38.3] — 2026-11-27
  Ajouté
    - Alibaba Qwen4 Max lit maintenant les liens collés (🔗), désormais
      documenté par Alibaba. Il lit la page directement au lieu de lancer
      de nombreuses recherches pour en trouver des traces : beaucoup plus
      rapide.
  Corrigé
    - Alibaba (tous les modèles) : la lecture de lien 🔗 seule était
      refusée par Qwen ; la recherche web et la réflexion, exigées avec
      elle, sont maintenant ajoutées d'office.
    - Sources : les liens de redirection Google (« Url google.com »)
      affichent la vraie adresse ; au-delà de 20 sources, la liste est
      repliée par défaut.

[1.38.2] — 2026-11-27
  Corrigé
    - Alibaba Qwen4 Max répond de nouveau : ses lignes de flux commencent
      par « data: » sans l'espace qu'attendait ChatJPT (l'espace est
      facultatif dans la norme). Les deux formes sont maintenant lues, pour
      tous les fournisseurs.
    - Une réponse qui se termine sans aucun texte ne tourne plus sans fin :
      un message clair indique que le modèle a seulement réfléchi, ou montre
      le début de ce qui a été reçu quand c'est illisible.

[1.38.1] — 2026-11-27
  Corrigé
    - Alibaba Qwen4 Max ne tourne plus sans répondre : sa limite de sortie
      compte la réflexion et la réponse ensemble, et ChatJPT envoyait un
      budget de réflexion plus grand que cette limite. La limite ajoute
      maintenant le budget de réflexion à la place prévue pour la réponse.
    - Garde-fou pour tous les fournisseurs : si une réponse n'envoie plus
      rien pendant 5 minutes, la requête s'arrête avec un message clair au
      lieu de tourner sans fin.
  Ajouté
    - Upstage Solar Mini 4.5 (aperçu, −90 %) et Solar Pro 4 Contributor
      (−70 %, vos échanges servent à entraîner Solar ; le propriétaire du
      compte doit l'activer).
  Modifié
    - Claude Opus 4.5 affiche sa date d'arrêt (22 janv. 2027).
  Retiré
    - Grok Build 0.1 (fin de vie chez xAI le 19 nov. 2026).

[1.38.0] — 2026-11-20
  Ajouté
    - Google Gemini 4 Neon (code et agents, offre payante) : réflexion
      jusqu'à « Très profond ».
    - Alibaba Qwen4 Max, désormais le modèle Alibaba par défaut : réflexion,
      cache et 🌐 recherche web (la lecture des liens n'est pas documentée
      pour lui).
    - Meta Muse Ember 1.0 (rapide, très économique) et Muse Image 1.0 : Meta a
      maintenant un mode Image (0,01 $ l'image, 1 à 4 images, une photo jointe
      est modifiée).
    - MiniMax H3-Image et H3-Image Highspeed : 1K / 2K / 4K, une photo jointe
      est modifiée ; jamais relancé automatiquement (chaque requête est
      facturée).
    - DeepSeek Flash : 🌐 recherche web et 🔗 lecture des liens, avec leurs
      sources.
    - Effort « Ultra » de Perplexity (Claude Opus 5.5, le plus complet, très
      long).
    - Bria : « Retirer le fond (RMBG 3) » pour les détourages les plus nets.
  Modifié
    - Recraft V4.1 Flash V2 remplace V4.1 Flash.
    - « Remplacer le fond » de Bria utilise Fibo 2 et conserve les pixels du
      sujet.
    - Perplexity : la requête envoie maintenant « effort » (ancien « preset »).
    - Mistral Medium 3.5 affiche sa date d'arrêt (30 avr. 2027).
  Retiré
    - Claude Sonnet 4.5 (retiré par Anthropic le 30 nov. 2026) et le ⚡ mode
      rapide de Claude Opus 4.8 (supprimé le même jour).

[1.37.0] — 2026-11-20
  Ajouté
    - Usage affiché partout : sous chaque image, retouche, vidéo et voix, la
      même ligne que pour les réponses texte, dans la meilleure unité donnée
      par chaque fournisseur — tokens (OpenAI, Gemini, Grok), coût exact
      (Grok), images (Alibaba, MiniMax), secondes de vidéo (Alibaba), crédits
      Recraft (1 000 = 1 $). La ligne du 🎧 Podcast compte aussi les tokens de
      l'écriture du script.
    - Le total de la conversation additionne maintenant les tokens des images
      et des voix, les images, les crédits Recraft et le coût ; les lignes
      reviennent à la réouverture d'une conversation. Bria, les voix Grok et
      les vidéos MiniMax ne renvoient aucun usage : pas de ligne pour eux ;
      les vidéos ne sont pas enregistrées, donc absentes du total.

[1.36.1] — 2026-11-20
  Corrigé
    - Les clés API ne disparaissent plus après un redémarrage : leur
      chiffrement dépendait de la version du navigateur, qui change à chaque
      mise à jour (souvent appliquée au redémarrage). Les clés utilisent
      maintenant un format stable ; celles enregistrées par les versions
      précédentes sont récupérées automatiquement (jusqu'à environ deux ans de
      mises à jour du navigateur) puis converties. Une clé encore illisible
      est conservée et un message demande de la saisir de nouveau.

[1.36.0] — 2026-11-17
  Ajouté
    - OpenAI GPT-6.2 Astra (le plus puissant, désormais par défaut) et
      GPT-6.2 Sol (équilibré, usage courant) : réflexion avec son résumé,
      ⚡ Ultrafast (3× le prix jusqu'au 28 février 2027, puis 6×).
    - Google Gemini 4 Hydrogen (rapide, offre gratuite, désormais par défaut)
      avec le nouveau niveau de réflexion « Très profond », et Gemini 4 Carbon
      (le modèle de raisonnement le plus puissant de Google).
    - Vidéo Gemini Omni 1.2 (désormais par défaut) : durée de 4 à 15 s,
      résolution de 360p à 4K, et photos jointes utilisées comme 1re image,
      1re et dernière image (10 s au plus) ou jusqu'à 6 références.
  Modifié
    - Gemini ne conserve plus vos requêtes : ChatJPT demande à Google de ne
      pas stocker les requêtes de chat et d'image (store: false).
    - Dates d'arrêt affichées dans le nom des modèles : GPT-5, GPT-5 mini,
      GPT-5 nano et o3 (11 déc. 2026), GPT-4o, GPT-4o mini, GPT-4.1 et
      GPT-4.1 mini (14 janv. 2027), GPT Image 2 (10 févr. 2027), GPT-5.1 et
      GPT-5.4 nano (1er avr. 2027), Nano Banana original (15 mars 2027),
      Gemini 3.1 Flash Lite (7 mai 2027) ; Gemini Omni 1.1 passe à 1.2 le
      3 déc. 2026.
    - Le niveau de réflexion « Minimal » n'est plus proposé pour Gemini 4 et
      Gemini 3.1 Pro, qui ne l'acceptent pas.
  Corrigé
    - Mistral Large 4 avec la réflexion coupée : Mistral refuse maintenant
      l'effort « none », ChatJPT envoie donc « low », son minimum.
    - SVG de GPT Image 2.6 : OpenAI exige maintenant le modèle de texte qui
      écrit le SVG (« SVG generation requires 'svg.model' »). Nouveau menu
      « Auteur du SVG » (GPT-6.2 Sol par défaut, GPT-6.2 Astra, GPT-6.1 Terra,
      GPT-6 Luna) ; sans sélection d'auteur sur le compte, nouvel essai
      automatique sans ce paramètre.

[1.35.3] — 2026-11-10
  Ajouté
    - Claude Fable 5.2, le nouveau modèle le plus performant d'Anthropic,
      désormais le modèle Claude par défaut : réflexion toujours active avec
      son résumé, cinq niveaux d'effort, repli automatique, outils web récents,
      PDF avec citations. Moins cher que Fable 5.1 (8 $ / 40 $ par million de
      tokens au lieu de 10 $ / 50 $).
    - ⚡ Le mode rapide de Claude fonctionne aussi avec Fable 5.2 (2× le prix).

[1.35.2] — 2026-11-05
  Modifié
    - Ligne des clés API (panneau replié) : une pastille arrondie par
      fournisseur, espacement régulier ; clés absentes atténuées. Les quatre
      régions Alibaba partagent une seule pastille « Alibaba ✓ n/4 », avec le
      détail par région au survol.

[1.35.1] — 2026-11-05
  Ajouté
    - Cohere North Small Translate : modèle de traduction pour plus de 50
      langues et variantes régionales (fonctionne avec la clé d'essai
      gratuite ; contexte de 16k, texte d'entrée compris).

[1.35.0] — 2026-11-05
  Ajouté
    - Alibaba : 🌐 recherche web avec sources et 🔗 lecture des liens pour
      Qwen 3.7, Qwen 3.8 et GLM-5.2 (par l'API Responses, la seule qui renvoie
      les sources).
    - Alibaba : 📄 PDF lus directement par Qwen 3.8 Max et Flash (même
      interrupteur que Claude ; Qwen facture aussi 0,0033 $ par page analysée).
    - Alibaba : cache explicite — la conversation est relue à environ 10 % du
      prix au lieu de 20 %.
    - Images : Wan 2.7 Image Pro (jusqu'à 4K), Wan 2.7 Image et Z-Image Turbo
      (très rapide, économique) ; jusqu'à 6 images d'un coup ; tailles 2K et
      4K.
    - 🎬 Vidéo Qwen : nouvelles régions États-Unis (Virginie) et Hong Kong de
      Qwen Cloud, chacune avec son champ de clé ; Wan 3.0 (jusqu'à 30 s, avec
      son), Wan 3.0 Prime (plus rapide) et HappyHorse 1.1 ; photos jointes en
      1re image, en références ou en 1re et dernière image.
    - Vidéo (Grok et Qwen) : le menu « Photos jointes (📎) » est toujours affiché,
      avec « Aucune — vidéo à partir du texte seul » quand aucune photo n'est jointe.
    - 🔬 Qwen Deep Research (région Chine continentale) : questions de cadrage,
      puis rapport sourcé ; avancement (plan, requêtes, sites) dans le bloc 🧠.
    - GLM-5.2 Fast (1,5 à 2× plus rapide).
  Modifié
    - Qwen Max, Plus, Flash et Qwen3 Coder Flash sont marqués « ancienne
      génération » (Qwen Cloud ne les recommande plus).

[1.34.0] — 2026-11-05
  Ajouté
    - 𝕏 Recherche sur X (nouvel interrupteur Grok) : Grok cherche dans les
      publications et profils de X en temps réel et cite les publications dans
      les Sources. Environ 5 $ pour 1 000 publications lues, en plus des tokens.
    - Grok 4.20 Multi-agents (recherche approfondie) : 4 agents (rapide, par
      défaut) ou 16 agents (plus complet, bien plus de tokens).
    - 🚀 Prioritaire (nouvel interrupteur Grok) : réponses plus rapides aux
      heures chargées, 2× le prix, facturé seulement si xAI l'accorde.
    - Vidéos Grok à partir des photos jointes : 1re image, références
      (personnages, objets ; <IMAGE_0>, <IMAGE_1>… dans la consigne) ou 1re et
      dernière image (Imagine Vidéo 1.5), plus une voix préréglée.
    - ✏️ Modifier la vidéo pour Grok (vidéos de 8,7 s au plus).
    - Mode Voix (Grok) : menu « Expression » avec 14 sons (pause, rire,
      soupir…) et 12 manières de dire (chuchoter, doucement, lentement,
      chanter…) ; dans un 🎧 Podcast, le ton de chaque réplique est maintenant
      appliqué par Grok.
    - Coût exact de chaque réponse Grok affiché dessous, et part relue en cache
      aussi pour OpenAI, Grok, Meta et MiniMax.
  Modifié
    - Grok Imagine (Qualité), retiré par xAI le 2 nov., est remplacé par Grok
      Imagine 1.0 (0,02 $) ; Imagine 2.0 gagne un réglage Qualité (auto /
      basse / moyenne) ; 16 formats d'image au lieu de 5 ; jusqu'à 4 images
      d'un coup.
    - Grok 4.3 : réflexion réglable (interrupteur 🧠 avec effort).
    - Vidéos Grok : 4 à 15 secondes (8 par défaut), 480p / 720p / 1080p,
      9 formats.
    - Grok 4.7 garde sa réflexion (chiffrée) d'un tour à l'autre.
    - Les requêtes Grok portent un identifiant de conversation (meilleur
      cache).
    - Les sources sans titre reçoivent un libellé lisible tiré de leur adresse
      (« Publication de @… », « Profil de @… », nom de la page) au lieu du seul
      domaine.

[1.33.0] — 2026-11-05
  Ajouté
    - Claude Haiku 5.5 (rapide, économique, réflexion toujours active).
    - ⚡ Mode rapide pour Claude Opus 5.5, Opus 5 et Opus 4.8 (nouvel
      interrupteur) : jusqu'à 2,5× plus de texte par seconde, 2× le prix. Si
      Anthropic le refuse (accès, capacité), la réponse arrive en vitesse
      normale avec un message.
    - 📄 PDF lus en images (nouvel interrupteur Claude, désactivé par défaut) :
      Claude reçoit le PDF lui-même et voit les pages (graphiques, tableaux,
      mise en page) au lieu du seul texte extrait, et indique la page après
      chaque passage cité, ex. « (📄 rapport.pdf, p. 12) ». 2 à 4× plus de
      tokens. Les autres fournisseurs reçoivent toujours le texte. Pour un PDF
      scanné, nouveau choix « 📄 Envoyer le PDF à Claude ».
    - Cache automatique pour Claude : la conversation déjà envoyée est relue à
      environ 10 % du prix au message suivant. La ligne de tokens indique la
      part en cache (« dont 2 000 lus en cache »).
    - Quand un filtre de sécurité refuse (Fable 5.1, Fable 5, Opus 5.5, Opus 5,
      Sonnet 5.5), Anthropic relance la demande sur le modèle qu'il recommande ;
      une note indique quel modèle a répondu.
  Modifié
    - Claude Opus 4.8 et 4.7 peuvent maintenant réfléchir (interrupteur 🧠,
      avec sélecteur d'effort) ; Opus 4.6 et Sonnet 4.6 passent du budget de
      tokens à la réflexion adaptative avec effort.
    - 🌐 Recherche web et 🔗 lecture des liens : outils 2026 pour Claude 4.6 et
      suivants ; Claude filtre les résultats avant de les lire (plus juste,
      moins de tokens).
    - Les longues recherches web de Claude mises en pause par le serveur
      reprennent toutes seules.
    - Claude Sonnet 4.5 affiche sa date d'arrêt (30 nov. 2026).
  Retiré
    - Claude Sonnet 4 et Opus 4 (retirés par Anthropic).
  Corrigé
    - Deux PDF joints d'un coup : le second échouait (« Impossible de lire »).

[1.32.0] — 2026-11-05
  Ajouté
    - 🔬 Deep Research de Gemini : deux nouvelles entrées dans la liste des
      modèles Google, « Deep Research » (environ 1 à 3 $ la recherche) et
      « Deep Research Max » (le plus complet, environ 3 à 7 $).
      • L'agent de Google propose d'abord un plan de recherche : ▶ Lance-le,
        ✏️ modifie-le (décris les changements, un nouveau plan revient) ou
        abandonne-le.
      • La recherche tourne ensuite chez Google pendant plusieurs minutes
        (jusqu'à 60) : temps écoulé, nombre de recherches web et dernière
        étape affichés en direct. Fermer ou recharger la page ne la perd pas :
        le suivi reprend à la réouverture de la conversation. ⏹ Arrêter
        l'annule.
      • Le rapport final arrive avec ses sources (liste cliquable), ses
        graphiques et images, et le nombre de tokens ; il est enregistré dans
        la conversation, tu peux donc poser des questions de suivi à
        n'importe quel autre modèle.
  Corrigé
    - Les titres Markdown (# à ######) des réponses s'affichent maintenant
      comme de vrais titres au lieu des « # » bruts (hashtags et commentaires
      de code intacts).
    - Plus de grand vide au-dessus des blocs de code ni de bandes vides dans
      leur en-tête ; les lignes vides en trop autour des blocs de code et des
      tableaux sont retirées.

[1.31.0] — 2026-11-05
  Ajouté
    - Tes propres voix Gemini (onglet 🎙️ Voix, boutons « ＋ Créer une voix »
      et « 🎤 Cloner une voix ») :
      • Créer : décris une voix nouvelle (anglais conseillé), avec nom,
        langue principale et genre facultatifs ; Google renvoie un extrait
        à écouter et la voix est choisie.
      • 🔀 Remixer : pars d'une voix existante (« plus âgée », « accent
        britannique »…), depuis la fenêtre Créer ou depuis n'importe quelle
        carte de 🔎 Parcourir les voix.
      • Cloner : deux enregistrements de la même personne, par fichier ou au
        🎙️ micro : un extrait de 10 à 30 s et la phrase de consentement lue
        mot pour mot (affichée dans la langue choisie, 30 langues). Ils sont
        convertis en WAV 24 kHz mono, comme le recommande Google. Comptes
        Google payants seulement ; case de consentement obligatoire.
      • « Mes voix » dans le menu Voix et dans 🔎 Parcourir les voix, avec
        🗑️ suppression. Google les garde dans ton projet (200 au plus,
        effacées après 1 an sans usage).
    - Un dialogue à 2 voix (ou un 🎧 Podcast) avec une de tes voix est lu
      réplique par réplique puis réuni, comme Google l'exige pour ces voix.

[1.30.0] — 2026-11-05
  Ajouté
    - 🔎 Parcourir les voix (Gemini, onglet 🎙️ Voix) : la bibliothèque de
      Google, 150+ voix, avec une recherche libre (nom et description), des
      filtres par langue, genre, hauteur, usage et accent, et une carte par
      voix (langue et région, accent, description, personnage, usages).
      ▶ Écouter lit une courte phrase dans la langue de la voix (≈ 0,001 $,
      gardée pour la session) ; ⭐ Favori met la voix en tête du menu
      Voix ; Choisir la prend comme Voix 1 ou Voix 2. Le menu Voix liste
      maintenant les ⭐ Favoris, les voix de la bibliothèque choisies, puis
      les 30 voix studio ; le 🎧 Podcast les propose aussi.
    - Les formats d'image Nano Banana suivent le modèle choisi : 14 formats
      avec Nano Banana 2.1, 2 et 2 Lite (dont les panoramiques 4:1, 1:4, 8:1
      et 1:8), 10 avec Pro et Original. Un format absent du modèle se
      replie sur le plus proche (8:1 → 21:9), et ton choix revient avec le
      modèle suivant.
  Corrigé
    - Nano Banana Original recevait la résolution 2K / 4K, qu'il n'accepte
      pas : le menu Résolution est maintenant bloqué sur 1K pour Original et
      2 Lite.

[1.29.0] — 2026-11-04
  Ajouté
    - GPT Image 2.6 Sunburst (qualité) et Flare (rapide), sortis aujourd'hui
      chez OpenAI. Avec eux, le panneau Image ajoute :
      • Sortie : Image, 🎞️ GIF animé ou SVG (vectoriel). Pour un GIF, décris
        le sujet et le mouvement, puis choisis le nombre d'images (2 à 16, 9
        par défaut) et la vitesse (60 à 1000 ms par image) ; l'infobulle
        donne la durée d'une boucle. Le GIF s'anime dans la conversation et
        se télécharge en .gif (images de 512 px de côté). OpenAI peut exiger
        l'accès à son aperçu GIF.
      • Complexité (Auto, Faible, Moyenne, Élevée) : ce que le modèle planifie
        avant de dessiner, sans surcoût.
    - ⚡ Ultrafast pour GPT-6 Astra et GPT-6.1 Sol : une case sous la zone de
      saisie pour des réponses beaucoup plus rapides, à 6 fois le prix
      normal. Elle ne s'applique jamais à la transcription des PDF ni aux
      scripts de podcast.
  Amélioré
    - 🖍️ Annoter et 💬 Commenter avec OpenAI envoient maintenant l'image
      originale et un calque d'annotation transparent (le champ « markup »
      natif d'OpenAI), pour des retouches plus précises.
    - Liste des modèles Gemini nettoyée : Gemini 3.7 Flash et 3.5 Flash
      retirés (Google les redirigeait déjà vers 3.8 et 3.6 Flash) ; Gemini
      2.5 Pro et 2.5 Flash affichent leur date d'arrêt (1er décembre 2026) ;
      Nano Banana 2 est indiqué comme remplacé par 2.1.

[1.28.1] — 2026-11-03
  Corrigé
    - Le message d'accueil cite maintenant les six modes (Chat, Vibe Coder,
      Code, Image, Vidéo et Voix) au lieu de trois.
    - Les raccourcis clavier de l'écran d'accueil sont traduits (Enter /
      Shift+Enter en anglais et en espagnol) ; ils restaient en français.

[1.28.0] — 2026-11-03
  Ajouté
    - Tes propres voix chez Alibaba (Qwen), dans l'onglet 🎙️ Voix : les
      boutons « ＋ Créer une voix » et « 🎤 Cloner une voix » apparaissent
      aussi pour Alibaba. Les deux sont gratuits.
      • Cloner : enregistrement de 10 à 20 s (60 s au plus, WAV, MP3 ou
        M4A, 10 Mo au plus), langue de l'enregistrement, réduction du bruit
        de fond, case de consentement obligatoire. Fonctionne dans les deux
        régions. Alibaba examine la voix avant de l'activer : elle
        s'affiche « (en examen) », puis devient utilisable ; une voix
        refusée est grisée.
      • Créer à partir d'une description (en anglais ou en chinois), avec
        un extrait à écouter — région Chine continentale seulement (limite
        d'Alibaba) ; en région International, un message explique quoi
        faire.
      • Chaque voix est liée à son modèle (Flash ou Plus) : « Mes voix »
        montre celles du modèle et de la région choisis, garde le nom que tu
        leur as donné et permet de les supprimer. Tes voix servent aussi
        dans le 🎧 Podcast.

[1.27.0] — 2026-11-03
  Ajouté
    - Le 🎧 Podcast fonctionne avec tous les fournisseurs du mode Voix :
      Alibaba Qwen, xAI Grok, OpenAI et MiniMax rejoignent Gemini. Le bouton
      est à côté du choix de voix. Voix 1 et Voix 2 proposent les voix du
      fournisseur (avec MiniMax, tes propres voix créées ou clonées aussi).
    - Chaque réplique est lue séparément avec la voix de son animateur (trois
      à la fois), puis tout est réuni en un seul fichier WAV avec un court
      silence entre les répliques. Les réglages du panneau (vitesse,
      langue…) s'appliquent. Un ton entre parenthèses, « Sam (amusé) : … »,
      devient la consigne pour Qwen et OpenAI, et une émotion MiniMax
      (joyeuse, chuchotée, triste…).
    - Si une réplique échoue, le podcast s'arrête et affiche l'erreur du
      fournisseur.

[1.26.0] — 2026-11-03
  Ajouté
    - Mode 🎙️ Voix avec quatre fournisseurs de plus (choisis le fournisseur,
      puis l'onglet Voix) :
      • Google Gemini (3.8 Flash TTS / Flash-Lite TTS, 30 voix studio) : une
        voix, ou un dialogue à deux voix — une réplique par ligne, « Nom :
        texte », avec un ton facultatif entre parenthèses. Champ Style pour
        le ton de toute la lecture ; sons comme <laugh> ou <short pause>.
      • 🎧 Podcast (Gemini) : un modèle texte au choix écrit le script à
        partir de tes fichiers joints, de la conversation ou d'un sujet —
        dialogue entre deux animateurs ou monologue à une voix, durée (≈ 2 à
        15 min) et langue. Tu relis et corriges le script, puis Gemini le
        lit. Le script reste consultable sous le lecteur.
      • Alibaba Qwen (Qwen-Audio 3.1 TTS Flash / Plus) : 120+ voix en 50+
        langues (voix chinoises avec une clé Chine continentale), consigne
        de ton et de rythme, langue, vitesse, hauteur, volume, balises
        d'émotion comme [excited] ou [laughing].
      • xAI Grok : voix intégrées et voix créées dans la console xAI, 20
        langues, vitesse, lecture des nombres, balises comme [laugh] et
        <whisper>…</whisper>.
      • OpenAI (GPT-Audio 1.5, 13 voix, consigne de ton) : ChatJPT demande au
        modèle de lire mot à mot et t'avertit si sa lecture s'en écarte.
      Les textes longs sont découpés automatiquement et réunis en un seul
      fichier MP3 ou WAV.

[1.25.0] — 2026-11-03
  Ajouté
    - ⏩ Prolonger sous chaque vidéo Gemini Omni et Grok : décris la suite
      (facultatif). Omni ajoute environ 10 s par tour, jusqu'à 40 s au
      total, en gardant personnages, mouvement et son cohérents ; Grok
      ajoute 2 à 10 s (vidéo de départ de 15 s au plus : une vidéo Grok de
      10 s se prolonge donc une fois). Le bouton se grise à la limite.
    - ✏️ Modifier la vidéo (Gemini Omni) : change un élément par une
      consigne (ex. « rends le violon invisible »), le reste est conservé ;
      modifications et prolongations s'enchaînent.

[1.24.0] — 2026-11-03
  Ajouté
    - Nouveau mode 🎙️ Voix (MiniMax) : tu écris un texte et tu obtiens un
      fichier audio dans la conversation (lecteur + téléchargement, conservé
      après rechargement). Speech 2.8 HD ou Turbo, toutes les voix de MiniMax
      groupées par langue, émotion, vitesse, hauteur, volume, langue, effet
      sonore, MP3 / WAV / FLAC. Des sons comme (laughs) et des pauses <#1.5#>
      s'écrivent dans le texte. Les textes longs sont découpés
      automatiquement et réunis en un seul fichier MP3.
    - Tes propres voix : en créer une à partir d'une description (3 $) ou en
      cloner une à partir d'un enregistrement de 10 s à 5 min (1,50 $, case
      de consentement obligatoire) ; les lister et les supprimer.

[1.23.0] — 2026-11-03
  Ajouté
    - Nouveau fournisseur : MiniMax (groupe Chine, plateforme
      internationale).
      • Chat : MiniMax M3.1 Flash (réfléchit toujours ; choisis l'effort,
        de Léger à Maximum) et MiniMax M3 (réflexion 🧠 activable) ;
        contexte d'un million de jetons, images jointes lues, recherche
        web 🌐 (0,01 $ la recherche ; MiniMax ne liste pas ses sources).
      • Images : Image-01 (0,0035 $ l'image), 8 formats, jusqu'à 9 images
        d'un coup, graine, optimisation automatique de la consigne ; une
        photo de personne jointe sert de référence (le visage est conservé).
      • Vidéo : Hailuo 2.3 (768P 6 ou 10 s, ou 1080P 6 s), Hailuo 2.3 Fast
        (à partir d'une image) et Hailuo 02 ; une image jointe devient la
        première image. Les modèles H3, plus récents, ne sont pas encore
        appelables depuis un navigateur (MiniMax bloque la requête).

[1.22.0] — 2026-11-03
  Ajouté
    - Nouveau fournisseur : Bria (images seulement, entraîné sur des images
      sous licence), dans un nouveau groupe de clés « Israël ». Le choisir
      fait passer ChatJPT à l'onglet Image. Modèles : Fibo 2 (qualité ; la
      consigne est d'abord reformulée par Google Gemini) et Fibo Lite
      (rapide, sans passage par Google). Options : jusqu'à 21 formats,
      résolution 1 ou 4 Mpx, 4 rendus photo, graine ; une photo jointe sert
      de point de départ.
    - Trois menus Bria sous chaque image, de n'importe quel fournisseur
      (clé Bria requise) :
      • 🪄 Bria : retirer le fond (ou dire ce qu'on garde), le remplacer ou
        le flouter, retirer le sujet, effacer ou remplir une zone, retirer
        un objet en le nommant, ajouter ou remplacer un objet, réécrire le
        texte de l'image, modification libre avec Fibo, fusion.
      • 🎨 Bria Style : restaurer une vieille photo, coloriser, changer le
        style (13 styles ou le tien), l'éclairage ou la saison, croquis →
        image, améliorer, résolution ×2 / ×4, agrandir le cadre, recadrer
        sur le sujet.
      • 🛍️ Bria Produit : détourage produit, packshot, ombre, mises en
        scène (par texte ou image de référence), intégrer un produit dans
        une scène, produit tenu en main, essayage virtuel, véhicules (mise
        en scène, effets, harmonisation, reflets, pneus) et déclinaison
        d'une pub finie en 10 formats au plus.
  Amélioré
    - Quand Bria est choisi, ✂️ Retirer le fond, ⬚ Format et ✏️ Modifier
      passent par Bria.

[1.21.0] — 2026-11-03
  Ajouté
    - Nouveau fournisseur : Recraft (images seulement), dans un nouveau
      groupe de clés « Royaume-Uni ». Le choisir fait passer ChatJPT à
      l'onglet Image (Chat, Vibe Coder et Code sont grisés). 21 modèles
      avec leur prix : V4.1 (Flash, Pro, Utility pour les produits et
      maquettes), V4 Styles, V4, V3 et V2, dont des modèles vectoriels
      qui produisent des images SVG.
    - Options Recraft dans le panneau Image : jusqu'à 6 images d'un coup,
      styles prédéfinis (V2 / V3) et tes propres styles créés à partir de
      1 à 10 images de référence, palette de couleurs et couleur de fond,
      éléments à éviter, mots placés à des endroits précis (V3), photo
      jointe comme point de départ (ressemblance réglable), « Améliorer ma
      consigne » et solde Recraft restant.
    - Réglages fins : graine (pour retrouver la même image), niveau de
      créativité et « sans texte » (V3), poids des couleurs, les 14 formats
      Recraft et des tailles exactes en pixels, import d'un style existant
      par son identifiant.
    - Menu 🖌️ Recraft sous chaque image, de n'importe quel fournisseur
      (clé Recraft requise) : retirer, remplacer ou générer le fond,
      effacer ou repeindre une zone, remix, vectoriser en SVG, agrandir
      (net ou créatif), améliorer les détails (normal ou subtil), agrandir
      la toile par côté ou dézoomer, vectoriser pour la découpe (formes
      sans chevauchement). Les retouches suivent les variantes, le style et
      les éléments à éviter du panneau, et fonctionnent aussi sur les
      images SVG (résultat vectoriel).
    - Les images SVG s'affichent sans danger et se téléchargent en .svg.
  Amélioré
    - Avec une clé Recraft, ✂️ Retirer le fond (vraie transparence) et
      ⬚ Format (prolonge l'image au-delà de ses bords, l'original reste
      intact) passent par Recraft.
  Corrigé
    - Les menus sous une image (Format, Animer, Recraft) étaient coupés
      quand l'image était en haut de la conversation : ils s'ouvrent
      maintenant vers le bas s'il manque de place au-dessus.
    - Les noms des modèles d'image se traduisent de nouveau au changement
      de langue.
    - En mobile, les listes du panneau Image ne dépassent plus de l'écran.

[1.20.0] — 2026-11-03
  Ajouté
    - Nouveau fournisseur : Upstage (Solar), dans un nouveau groupe de
      clés « Corée du Sud » (affiché sous la France). Modèles : Solar Pro 4
      (phare, contexte 512k) et Solar Mini 4 (rapide, très économique).
      Texte seulement ; langues officielles : anglais, coréen et japonais.
      La réflexion 🧠 peut être activée ou coupée.
  Amélioré
    - Joindre une image avec un modèle qui ne lit pas les images
      (DeepSeek, Upstage, certains modèles Qwen, Cohere et Mistral…)
      affiche maintenant un avertissement, et l'image n'est plus envoyée
      à ce modèle (la requête échouait). Le modèle est prévenu qu'une
      image était jointe ; elle reste dans la conversation pour les
      modèles qui la lisent, y compris en comparaison.
    - Les images BMP et AVIF sont converties en JPEG à la pièce jointe.
  Corrigé
    - Les images d'autres formats (HEIC, TIFF…) et les fichiers binaires
      étaient lus comme du texte : des mégaoctets de caractères illisibles
      partaient au modèle (erreur « conversation trop longue »). Ils sont
      maintenant refusés, avec un message qui dit quoi faire.
    - Un fichier illisible garde son message d'erreur, au lieu d'être
      remplacé par « N fichier(s) prêt(s) ».

[1.19.0] — 2026-11-03
  Ajouté
    - Nouveau fournisseur : Meta (Muse), dans le groupe de clés
      « États-Unis ». Modèles : Muse Spark 1.3 (dernier, recommandé), Muse
      Wonder (aperçu, le plus puissant) et Muse Spark 1.3 Contributor
      (beaucoup moins cher, mais Meta utilise vos conversations pour
      entraîner ses modèles — indiqué dans son nom). La réflexion est
      toujours active : choisissez l'effort, de Minimal à Maximum ; un
      résumé de la réflexion s'affiche. Recherche web 🌐 avec sources,
      images et PDF joints. Meta ne conserve pas la conversation.
    - Nouveaux modèles OpenAI : GPT-6.1 Terra, GPT-6 Sol, GPT-5.6 Sol,
      GPT-5.6 Terra, GPT-5.6 Luna et Chat Latest (le modèle Instant de
      ChatGPT). Les modèles GPT-6 et GPT-5.6 affichent un résumé de leur
      réflexion.
  Amélioré
    - Les fichiers Word (.docx) et Excel (.xlsx) sont maintenant vraiment
      lus : le texte, les tableaux et les feuilles de calcul (dates
      comprises) sont envoyés au modèle, au lieu du contenu illisible du
      fichier.
    - Le groupe de clés États-Unis répartit ses 6 clés en colonnes égales.
  Corrigé
    - Régénérer 🔄 renvoie aussi les images jointes : une question sur une
      photo était régénérée sans la photo.
    - Réflexion coupée : GPT-6 Luna (et les nouveaux modèles GPT-6 / 5.6)
      la coupent vraiment ; GPT-6 Astra et 6.1 Sol restent à leur niveau
      le plus léger.
    - Une réponse coupée faute de place affiche le bouton « Continuer »,
      et une panne au milieu d'une réponse affiche son erreur (OpenAI,
      Grok et Meta avec réflexion ou recherche web).
  Retiré
    - o4-mini, GPT-4.1 nano et GPT Image 1, arrêtés par OpenAI le
      23 octobre 2026.

[1.18.0] — 2026-11-02
  Ajouté
    - Nouveau fournisseur : Cohere (Toronto), dans le groupe de clés
      « Canada ». Modèles : Command A+ (dernier, raisonnement, images),
      Command A Reasoning, Command A Vision (images, documents), Command A
      (contexte de 256k), North Mini Code (code), Command R7B (rapide,
      économique) et Command A Translate (traduction). La réflexion
      s'active ou se désactive pour Command A+ et Command A Reasoning.
      Une clé d'essai gratuite est offerte.
  Amélioré
    - Les erreurs d'Alibaba indiquent maintenant la région utilisée
      (International ou Chine continentale), pour repérer une clé saisie
      dans la mauvaise région.

[1.17.0] — 2026-10-25
  Ajouté
    - Gemma 4, les modèles open source de Google, dans la liste Gemini :
      Gemma 4 31B et Gemma 4 26B A4B (plus rapide). Même clé que Gemini.
      La réflexion s'active ou se désactive ; images, consignes système et
      recherche web 🌐 fonctionnent. La lecture des liens 🔗 est masquée
      pour Gemma (non prise en charge par Google pour ces modèles).

[1.16.0] — 2026-10-25
  Ajouté
    - Nouveau fournisseur : Augure (Montréal), dans un nouveau groupe de
      clés « Canada ». Modèles : Ossington 5 (dernier, raisonnement),
      Rosedale One (premium, contexte de 1 M), Tofino 3 (rapide,
      économique) et Ossington 4.1 (droit canadien, français du Québec).
      Hébergé au Canada ou chez des partenaires européens, jamais aux
      États-Unis. La réflexion s'active ou se désactive (sauf Tofino 3,
      qui ne réfléchit pas) ; les images jointes sont acceptées. Comme
      l'exigent les conditions d'Augure, « Powered by Augure » s'affiche à
      côté de chaque réponse d'Augure.
  Corrigé
    - Le bloc de réflexion 🧠 ne s'affiche plus vide (« ~0 tokens ») quand
      un modèle n'envoie aucun texte de réflexion.
    - Certains modèles répondaient en espagnol à une question en
      français : la consigne de langue ne prend plus l'espagnol en
      exemple.
    - Une erreur survenue au milieu d'une réponse s'affiche maintenant au
      lieu d'être ignorée en silence.

[1.15.0] — 2026-10-25
  Ajouté
    - Nouveau fournisseur : Kimi de Moonshot AI (groupe Chine). Modèles :
      Kimi K3.1 Pro, Kimi K3.1 Pro Highspeed (plus rapide) et Kimi K3, tous
      avec entrée d'images. Ils réfléchissent toujours : choisissez
      l'effort (Léger, Élevé, Maximum) à côté du modèle ; la réflexion
      s'affiche dans le bloc 🧠 et est renvoyée à Kimi aux tours suivants,
      comme le recommande Moonshot. Kimi fonctionne aussi en mode
      comparaison. Plateforme internationale (platform.kimi.ai).

[1.14.0] — 2026-10-25
  Ajouté
    - Nouveau fournisseur : Mistral AI (France). Modèles : Mistral Large 4
      (aperçu, forfait payant), Mistral Medium 3.5 (agents, code), Mistral
      Small 4 (rapide, économique) et Codestral (code). La réflexion
      s'active ou se désactive ; elle s'affiche dans le bloc 🧠 habituel.
      Des images peuvent être jointes à Large 4 et Medium 3.5. Mistral
      fonctionne aussi en mode comparaison et pour la transcription des
      PDF scannés.
  Modifié / Amélioré
    - Les clés API sont regroupées par pays : États-Unis, France et Chine.
      La liste des fournisseurs utilise les mêmes groupes.
    - Les messages d'erreur affichent aussi, entre parenthèses, le message
      exact du fournisseur (par exemple une limite de débit plutôt qu'un
      modèle non inclus dans votre forfait), pour mieux comprendre le
      problème.

[1.13.0] — 2026-10-23
  Ajouté
    - L'éditeur d'image fonctionne maintenant avec Gemini (Nano Banana),
      Qwen Image et Grok Imagine, plus seulement OpenAI. L'édition passe par
      le fournisseur sélectionné s'il sait éditer les images, sinon par
      OpenAI (ou un autre fournisseur qui a une clé) ; l'éditeur de dessin
      indique le modèle utilisé.
      - Gemini, Qwen et Grok n'ont ni masque ni fond transparent : 🧽 Effacer
        envoie la zone peinte en rouge, et ✂️ Retirer le fond demande un fond
        vert uni, retiré ensuite dans votre navigateur (contours un peu moins
        fins qu'avec OpenAI).
      - En mode Image, une photo jointe est modifiée avec les quatre
        fournisseurs.
    - Trois nouveaux formats dans ⬚ Format, comme dans Grok : Photo 3:2,
      Cinéma 21:9 et Bannière 5:2 (Bannière masquée pour Gemini, qui ne la
      prend pas en charge). Les éditions Grok utilisent la résolution
      choisie dans le panneau Image.
    - Alibaba : un second champ de clé pour la région Chine continentale,
      sous celui de la région International. Le menu « Région » choisit à
      la fois la clé et le serveur ; si une seule clé est saisie, la région
      la suit, et un avertissement s'affiche si la région choisie n'a pas
      de clé.
    - 🎬 Animer (Grok), sous chaque image : la transforme en vidéo de
      10 secondes dont la première image est la vôtre, avec Grok Imagine
      Vidéo — toujours Grok, quel que soit le fournisseur sélectionné, donc
      une clé xAI est requise (le bouton et son menu l'indiquent). Trois
      choix, comme dans Grok :
      - ✏️ Avec une consigne : décrivez le mouvement dans le message suivant.
      - ⚡ Animation rapide : Grok anime l'image tout seul.
      - 🔁 Boucle : votre image est de nouveau imposée juste avant la fin, la
        vidéo finit donc là où elle commence et boucle sans coupure (elle se
        répète aussi en continu dans le lecteur).
  Corrigé
    - Grok : les outils de dessin échouaient sur une image tout juste
      générée (« l'image n'est peut-être plus disponible »). Les images Grok
      sont maintenant reçues directement plutôt que par un lien temporaire,
      ce qui les conserve aussi pour de bon dans la conversation.
    - Qwen (région International) : son stockage d'images interdit au
      navigateur d'en lire les pixels. Les outils qui en ont besoin sont
      grisés avec une explication au lieu d'échouer ; Modifier et Format
      fonctionnent toujours.
    - Les éditions Qwen gardent les proportions de l'image source, et
      Commenter ne laisse plus le marqueur numéroté dans le résultat.

[1.12.0] — 2026-10-23
  Ajouté
    - Éditeur d'image, outils de dessin (OpenAI GPT Image). Trois nouveaux
      boutons sous chaque image ouvrent un éditeur plein écran, avec une
      infobulle d'aide sur chaque contrôle :
      - 🧽 Effacer : peignez sur ce qui doit disparaître (en rouge
        translucide) et, si vous voulez, dites quoi mettre à la place. Un
        masque précis de la zone peinte est envoyé : seule cette zone change.
      - 🖍️ Annoter : dessinez sur l'image (6 couleurs, pinceau réglable) et,
        si besoin, expliquez vos dessins. Le modèle applique les changements
        et retire les annotations.
      - 💬 Commenter : cliquez pour épingler des notes numérotées à des
        endroits précis et écrivez une demande pour chacune. Chaque demande
        est appliquée à son endroit.
    - Chaque éditeur a Annuler le dernier trait, Tout effacer, Annuler (ou
      Échap) et Appliquer (actif dès qu'il y a quelque chose à appliquer). Le
      résultat est une nouvelle image dans la conversation, elle-même
      modifiable ; un fond retiré reste transparent.

[1.11.0] — 2026-10-23
  Ajouté
    - Éditeur d'image (OpenAI GPT Image 2.5), dans une barre d'outils sous
      chaque image — quel que soit le fournisseur qui l'a créée — avec une
      infobulle d'aide sur chaque option :
      - ✏️ Modifier : l'image s'affiche au-dessus de la zone de saisie ; votre
        message suivant décrit le changement (ex. « ajoute un chapeau »). Le
        résultat est une nouvelle image, elle-même modifiable : les
        modifications s'enchaînent.
      - ✂️ Retirer le fond : détoure le sujet sur fond transparent (PNG). La
        transparence est conservée lors des modifications suivantes.
      - ⬚ Format : Carré 1:1, Portrait 3:4, Story 9:16, Paysage 4:3, Grand
        écran 16:9 — le modèle complète les bords sans déformer le sujet.
      - 💾 Télécharger.
    - En mode Image avec OpenAI, une photo jointe est désormais modifiée selon
      votre message (elle était ignorée auparavant).
    - Les images transparentes s'affichent sur un damier : un fond retiré est
      clairement visible.
  Modifié / Amélioré
    - La légende des images et le bouton Télécharger sont maintenant traduits
      (ils n'existaient qu'en anglais / français).

[1.10.1] — 2026-10-18
  Ajouté
    - Gemini 4 Argon (gemini-4-argon), le nouveau modèle phare de raisonnement
      de Google (contexte de 1M tokens), désormais en tête de la liste Gemini.
      Niveaux de réflexion : Léger, Modéré, Profond. Sa limite de sortie est
      relevée à 32 000 tokens (64 000 en modes Code et Vibe Coder), car sa
      réflexion compte dans cette limite. La recherche web, la lecture de
      liens, le mode Comparaison et la transcription des PDF scannés
      fonctionnent avec lui.

[1.10.0] — 2026-10-17
  Ajouté
    - Les PDF scannés (pages composées d'images, sans texte) peuvent maintenant
      être lus. Quand vous en joignez un, une fenêtre propose deux choix, avec
      le coût affiché à l'avance :
      - Transcrire en texte (OCR) : le modèle sélectionné lit chaque page une
        seule fois et en extrait le texte. Aucune limite de pages (traitées
        trois par trois), une barre de progression avec les tokens déjà
        utilisés, un bouton Arrêter (les pages déjà faites sont conservées) et
        le coût réel à la fin. Le texte est ensuite joint comme un PDF normal :
        les questions suivantes coûtent peu.
      - Joindre les pages comme images : le modèle « voit » les pages (mieux
        pour les schémas), mais elles sont renvoyées à chaque question (coût
        plus élevé), et certains fournisseurs refusent au-delà d'environ
        100 pages.
    - Les modèles qui ne lisent pas les images (DeepSeek, GLM, Qwen Coder…)
      sont détectés et la fenêtre explique pourquoi. Avec Perplexity, seule
      l'option images est proposée (chaque requête de transcription lancerait
      des recherches web).

[1.9.2] — 2026-10-17
  Sécurité
    - PDF.js (qui lit le texte des PDF joints) passe de la 3.11.174, qui n'est
      plus maintenue, à la 6.4.299. La nouvelle version n'utilise plus eval, ce
      qui supprime à la racine le problème CVE-2024-4367.
    - La bibliothèque PDF.js et son worker (traitement en arrière-plan) sont
      désormais vérifiés par leur empreinte SHA-512 (recoupée sur deux CDN) ;
      un fichier modifié est refusé. L'ancienne version ne vérifiait pas le
      worker.
  Modifié / Amélioré
    - Extraction du texte des PDF plus rapide (environ 3× sur un document de
      14 pages).
  Note
    - Les PDF scannés (pages composées d'images) n'ont toujours pas de texte
      extractible : le modèle est prévenu que le PDF est scanné, comme avant.

[1.9.1] — 2026-10-17
  Sécurité
    - DOMPurify (qui nettoie les réponses des IA avant affichage) passe de la
      3.0.9 à la 3.4.17, ce qui corrige des contournements connus (ex.
      CVE-2024-45801), avec une nouvelle empreinte d'intégrité SRI.
    - Import de PDF : PDF.js fonctionne désormais avec isEvalSupported
      désactivé, la parade officielle à CVE-2024-4367 (exécution de
      JavaScript via une police de PDF piégée).
    - Aperçu HTML « Ouvrir dans un onglet » : la page générée s'ouvre
      maintenant dans un cadre sandboxé, comme l'aperçu intégré au chat ; elle
      ne peut plus accéder au stockage de ChatJPT (clés API).
    - Guide des clés API : conseil d'utiliser une clé distincte avec un
      plafond de dépenses mensuel, et d'utiliser ChatJPT sur un ordinateur de
      confiance.
  Retiré
    - Veo 3.1, Veo 3.1 Lite et Veo 3.1 Fast (arrêtés par Google le
      2026-10-22). La vidéo Gemini utilise désormais Gemini Omni 1.1 Flash.

[1.9.0] — 2026-10-17
  Ajouté
    - Nouveau fournisseur : Perplexity (Agent API). Les réponses cherchent
      toujours sur le web et citent leurs sources. Cinq niveaux, du plus rapide
      au plus approfondi : Recherche éclair (Fast), Recherche (Standard),
      Recherche multi-sources (Medium), Recherche approfondie (High, plusieurs
      minutes) et Agent de recherche avancé (X-High, très lent et coûteux).
    - Le bloc 🧠 montre la recherche en direct : les réflexions du modèle, les
      recherches lancées (🔎) et les pages ouvertes (🌐).
    - Les marqueurs de citation dans la réponse deviennent de petits liens
      cliquables (¹ ²) vers la source correspondante, et les sources sont
      listées sous la réponse.
    - Fonctionne en mode Comparaison. Le guide des clés API a une nouvelle
      section Perplexity.

[1.8.2] — 2026-10-17
  Ajouté
    - Modèles GLM de Z.ai : GLM-5.3 (réflexion toujours active, affichée dans le
      bloc 🧠), GLM-5.2 et GLM-5.1 (case thinking). Ils sont servis par Alibaba
      Cloud Model Studio, avec la même clé API que Qwen. L'API de Z.ai elle-même
      n'est pas utilisable depuis un navigateur (elle bloque les requêtes du
      navigateur, CORS) : passer par Alibaba est la façon d'utiliser GLM dans
      ChatJPT.
  Modifié / Amélioré
    - Le fournisseur « Qwen (Alibaba) » est renommé « Alibaba (Qwen, GLM) ». Votre
      clé et vos réglages enregistrés sont conservés.

[1.8.1] — 2026-10-16
  Ajouté
    - Qwen : Qwen3.7 Max, Qwen3.7 Flash (très économique), Qwen Flash et Qwen3
      Coder Flash. Le mode thinking est disponible sur Qwen3.7 Max, Qwen3.7 Flash
      et Qwen Flash.
    - Images Qwen : Qwen Image 3.0 (plus rapide et moins cher que 3.0 Pro), Qwen
      Image 2.1 Pro et Qwen Image 2.1 Turbo (économique).
  Retiré
    - Modèles Qwen absents du catalogue Qwen actuel : Qwen Turbo (remplacé par
      Qwen Flash), Qwen3 Max, Qwen3 Coder Plus (remplacé par Qwen3 Coder Flash)
      et Qwen Image Max.

[1.8.0] — 2026-10-06
  Ajouté
    - Claude : Fable 5.1 (dernier), Opus 5.5, Sonnet 5.5, Opus 5 et Sonnet 5. Sur
      les modèles à adaptive thinking toujours actif, un résumé lisible de la
      réflexion s'affiche dans le bloc 🧠, et un sélecteur d'effort (léger →
      maximum) remplace l'ancien budget de tokens.
    - OpenAI : GPT-6 Astra (dernier), GPT-6.1 Sol et GPT-6 Luna, passant par
      l'API Responses pour afficher un résumé de leur réflexion. Images : GPT
      Image 2.5 Sunburst (qualité) et Flare (rapide).
    - Gemini : 3.8 Flash (dernier), 3.7 Flash, 3.6 Flash et 3.5 Flash Lite.
      Images : Nano Banana 2.1 (dernier) et Nano Banana 2 Lite. Vidéo : Gemini
      Omni 1.1 Flash (avec audio généré), via la nouvelle Interactions API.
    - Grok : 4.7 (dernier), 4.6 et 4.5, avec réflexion visible (via l'API
      Responses de xAI) et sélecteur d'effort. Images : Grok Imagine 2.0. Vidéo :
      Grok Imagine Vidéo 1.5 et 1.5 Lite.
    - DeepSeek : V4 Pro et Flash, avec une vraie case thinking (activé /
      désactivé) et une profondeur réglable (reasoning effort).
    - Qwen : Qwen3.8 Max (dernier), Qwen3.7 Plus et Qwen3.8 Flash. Le mode
      thinking fonctionne désormais pour Qwen (affiché dans le bloc 🧠, avec un
      budget de réflexion). Images : Qwen Image 3.0 Pro.
    - Un message clair s'affiche quand Claude décline une demande (filtre de
      sécurité), au lieu d'une réponse vide.
  Modifié / Amélioré
    - Limite de sortie relevée pour les modèles dont la réflexion compte dans
      cette limite (Claude adaptatif, GPT-6, Grok 4.5+, DeepSeek avec thinking) :
      les longues réponses ne sont plus coupées.
    - Gemini 3.8 / 3.7 Flash : le niveau de réflexion « Minimal », refusé par ces
      modèles, est masqué.
    - Gemini Nano Banana 2 et Nano Banana Pro utilisent désormais leurs
      identifiants stables.
    - Les modèles Veo 3.1 indiquent leur date de fin (Google les arrête le
      2026-10-22 ; Gemini Omni les remplace).
  Retiré
    - Modèles arrêtés (ou sur le point de l'être) par leur fournisseur :
      DeepSeek V3 / R1 (deepseek-chat, deepseek-reasoner), Claude Opus 4.1,
      o3-pro, GPT Image 1.5 et 1 Mini, Imagen 4, Veo 2.0 et les previews d'images
      Gemini.
    - Vidéo OpenAI (Sora 2) : OpenAI a arrêté Sora 2 et son API Videos le
      2026-09-24, sans remplaçant. L'onglet Vidéo est désormais désactivé pour
      OpenAI.
  Corrigé
    - Le bouton « Afficher » du bloc de réflexion n'affichait jamais la réflexion
      (pour tous les fournisseurs). Il déplie et replie maintenant correctement.

[1.7.1] — 2026-06-09
  Ajouté
    - Claude Fable 5 (claude-fable-5), le modèle le plus capable d'Anthropic en
      disponibilité générale (contexte 1M tokens), ajouté à la liste des modèles
      Claude et affiché comme le dernier. Il utilise un adaptive thinking toujours
      actif (pas de case de réflexion configurable). La recherche web et la lecture
      de liens fonctionnent comme pour les autres modèles Claude.

[1.7.0] — 2026-06-08
  Ajouté
    - Lire les liens collés (case optionnelle 🔗, désactivée par défaut, distincte
      de la recherche web) : le modèle ouvre et lit le contenu réel de la ou des
      URL que vous collez dans votre message, au lieu de deviner d'après l'adresse.
      La page lue est affichée comme source cliquable. La récupération se fait sur
      le serveur du fournisseur (aucun CORS), donc ça fonctionne directement depuis
      le navigateur. Un avertissement signale que ça consomme plus de tokens (il
      lit toute la page). Disponible pour Gemini (outil url_context), Claude (outil
      web_fetch), OpenAI et Grok (outil web_search, qui sait aussi ouvrir une URL
      précise). Indisponible pour DeepSeek/Qwen (pas d'outil de lecture). Disponible
      aussi en mode comparaison.
  Modifié / Amélioré
    - Lecture de lien fiable pour OpenAI et Grok : ces API n'ont pas de primitive
      de lecture d'URL dédiée (seulement web_search, qui « décide » d'ouvrir une
      page ou non — lecture auparavant intermittente). En lecture de lien (sans
      recherche web large), la recherche est désormais restreinte au(x) domaine(s)
      de l'URL collée via allowed_domains, forçant le modèle à ouvrir cette page.

[1.6.2] — 2026-06-07
  Modifié / Amélioré
    - Les libellés de types de graphiques sont désormais entièrement localisés
      (FR/EN/ES) : le badge visible et le nom accessible (aria-label) affichent le
      nom traduit du type (ex. « Graphique à barres » / « Bar Chart » / « Gráfico
      de barras »).

[1.6.1] — 2026-06-07
  Ajouté
    - Espagnol (latino-américain) ajouté comme troisième langue d'interface. Le
      bouton de langue cycle désormais FR → EN → ES et affiche la langue
      actuelle. Toutes les chaînes de l'UI, les libellés de modèles et les
      exemples Vibe Coder sont traduits ; le README, le guide des clés API, la
      LICENSE et ce changelog comportent une section espagnole.

[1.6.0] — 2026-06-07
  Ajouté
    - Compteur de tokens : chaque réponse affiche sa consommation exacte
      (↑ entrée / ↓ sortie, telle que rapportée par l'API), plus un total par
      conversation dans la barre du bas. Tokens uniquement (pas d'estimation en
      $). Permet de voir ce que coûte réellement chaque échange.
    - Recherche web + Sources (toggle optionnel 🌐, désactivé par défaut) : le
      modèle cherche le web en temps réel et la réponse est suivie d'une liste
      « Sources » repliable (ligne entièrement cliquable, libellé lisible ou
      domaine). Disponible pour Gemini (grounding Google Search), Grok (xAI
      Agent Tools / API Responses), Claude (outil web_search) et OpenAI
      (web_search via l'API Responses). Une mention prévient que ça consomme
      plus de tokens (+ frais de recherche). Les sources persistent après
      rechargement. Le toggle (« 🌐 Recherche web + sources ») est aussi
      disponible en mode Comparaison (chaque modèle comparé l'utilise seulement
      si son fournisseur le supporte). Indisponible pour DeepSeek (pas de
      recherche native) et Qwen (DashScope n'expose pas les sources en mode
      compatible OpenAI).
  Corrigé
    - Mode comparaison : effacer le chat (ou changer/créer une conversation)
      alors qu'un choix de comparaison était encore en attente ne bloque plus
      l'envoi — l'état en attente est réinitialisé et les flux en cours sont
      arrêtés (il fallait auparavant recharger la page).
    - Les graphiques ne sont produits que lorsqu'une visualisation est
      explicitement demandée : un petit modèle pouvait auparavant renvoyer un
      graphique au lieu d'une réponse en texte (garde-fou ajouté au prompt).

[1.5.1] — 2026-06-07
  Ajouté
    - Édition d'une réponse de l'IA (✎) : remplace son texte sur place ; elle est
      re-rendue (code, tableaux, graphiques), sans régénération ni troncature. Le
      texte corrigé devient le contexte pour la suite. (Entrée = nouvelle ligne ;
      Ctrl/Cmd+Entrée = enregistrer.)

[1.5.0] — 2026-06-06
  Ajouté
    - Persistance des images (IndexedDB) : les images générées survivent
      désormais aux rechargements et aux changements de conversation. Les tours
      du mode image sont enregistrés dans la conversation (donc visibles dans la
      liste, la recherche et l'export). Stockées localement hors du quota
      localStorage ; le téléchargement (💾) reste la sauvegarde durable.
    - Le pouce 👎 agit sur l'IA : une note passive signale au modèle que la
      réponse n'a pas convenu (il se corrige au tour suivant), et une boîte
      « ↻ Améliorer » (raison facultative) régénère une meilleure réponse
      informée.
    - Le pouce 👍 signale de même au modèle de garder cette approche.
    - Lien « signaler un bug » dans la boîte du 👎, avec une confirmation pour
      distinguer un bug de l'app d'une simple réponse insatisfaisante.

[1.4.1] — 2026-06-06
  Ajouté
    - Bouton « revenir en bas » : apparaît quand on remonte lire pendant le
      streaming ; un clic ramène au dernier message.
    - Renommer une conversation : double-clic sur son titre dans le panneau
      (Entrée pour valider, Échap pour annuler, vide = titre auto).
  Modifié / Amélioré
    - Refactor interne : les cinq fonctions de streaming partagent un tronc
      commun postStream(), et les plafonds de tokens sont centralisés
      (TOKEN_LIMITS). Comportement inchangé.

[1.4.0] — 2026-06-06
  Ajouté
    - Conversations multiples : un panneau latéral (☰) pour créer, basculer,
      supprimer et tout exporter. Stockage clé-par-conversation avec migration
      automatique de l'ancienne conversation unique. Les plus anciennes ne
      sont jamais effacées en silence : la génération est bloquée avec un
      message clair (supprimer/exporter) avant d'atteindre la limite du
      navigateur.
    - Recherche dans la conversation (🔍) : surligne les correspondances avec
      navigation précédent/suivant ; insensible à la casse et aux accents.
    - Édition d'un message envoyé (✎) : la conversation est tronquée à partir
      de ce point et l'IA répond au prompt corrigé.
    - Régénérer une réponse avec un autre modèle (🔀) : même prompt, modèle
      différent, pour comparer rapidement.
    - Raccourci clavier : Échap arrête la génération en cours.
  Modifié / Amélioré
    - Streaming : auto-défilement « collant » — remonter lire ne se bat plus
      avec le défilement ; la coloration syntaxique est différée au rendu
      final (streaming bien plus fluide sur les gros blocs de code).
    - Les graphiques se réduisent pour tenir sur petit écran (plus de
      débordement) ; chaque canvas a un nom accessible (role=img + aria-label).

[1.3.0] — 2026-06-05
  Ajouté
    - Fournisseur Grok (xAI) — placé entre Gemini et DeepSeek (regroupement
      des modèles américains) :
        - Chat : grok-4.3 (flagship), grok-4.20 (raisonnement / non-raisonnement),
          grok-build-0.1. Streaming compatible OpenAI.
        - Image : grok-imagine-image-quality (synchrone), avec sélecteurs de
          format et de résolution.
        - Vidéo : grok-imagine-video (Grok Imagine) — 10 s, 720p, audio natif
          (submit + polling, comme Sora/Veo). 3e fournisseur vidéo après Sora/Veo.
    - Bouton « Effacer les clés » dans le panneau de clés : supprime toutes les
      clés API stockées du navigateur en un clic (avec confirmation) — pratique
      sur un ordinateur partagé.
  Corrigé
    - Les erreurs xAI (renvoyées sous forme de chaîne, et non d'objet) affichent
      désormais leur vrai message au lieu d'un « HTTP Error 400 » générique — les
      refus de modération de contenu sont maintenant clairs (Grok chat, image, vidéo).
  Modifié
    - Retrait d'un script de build tiers (MyNinja) chargé mais inutilisé : plus
      de JS tiers ni de télémétrie sur la page où l'on saisit les clés API.
    - Fichier source renommé de ChatJPT_1_2_0.html à ChatJPT_1_3_0.html.
    - Numéro de version mis à jour à 1.3.0 (en-tête et pied de page, FR/EN).

[1.2.0] — 2026-06-04
  Ajouté
    - Fournisseur DeepSeek (DeepSeek V3 chat, DeepSeek R1 raisonnement),
      streaming compatible OpenAI.
    - Fournisseur Qwen (Alibaba DashScope) : chat (qwen-max/plus/turbo,
      qwen3-max, qwen3-coder-plus) et génération d'images, avec une région
      DashScope au choix (International / Chine continentale).
    - Panneau de clés API repliable avec pastilles de statut par fournisseur
      (clé enregistrée / manquante), affichant désormais le nom de chaque
      fournisseur à côté de sa pastille de couleur.
    - Mode Comparaison : lancez le même prompt sur deux modèles côte à côte
      (tous fournisseurs, groupés par fournisseur), les deux réponses étant
      streamées en parallèle. Gardez celle que vous préférez en un clic — ou
      ignorez les deux ; seule la réponse gardée entre dans l'historique.
      Disponible en modes Chat et Code.
    - Mode Vibe Coder : un mode pour débutants (non-codeurs). Un mentor
      patient qui détecte votre langue, pose une question de clarification à
      la fois, présente un plan d'action en langage simple et ATTEND votre
      accord avant de construire, puis vous guide pas à pas — en pointant les
      boutons aperçu/téléchargement de l'app, en proposant des étapes
      suivantes concrètes et en anticipant les erreurs courantes.
    - Aperçu HTML en direct : toute page HTML complète affiche un bouton 👁
      qui la rend instantanément dans une iframe sandboxée (allow-scripts
      uniquement, sans accès same-origin — le code prévisualisé ne peut pas
      lire vos clés API stockées), avec une option « ouvrir dans un onglet ».
      Disponible dans tous les modes.
  Corrigé
    - Les grosses sorties (pages HTML complètes en un seul fichier) ne sont
      plus tronquées sur Gemini ni sur les fournisseurs compatibles OpenAI
      (DeepSeek, Qwen) : leur budget de tokens de sortie est relevé pour les
      modes générant beaucoup de code.
  Modifié
    - Fichier source renommé de ChatJPT_1_1_1.html à ChatJPT_1_2_0.html.
    - Numéro de version mis à jour à 1.2.0 (en-tête et pied de page, FR/EN).

[1.1.1] — 2026-06-01
  Ajouté
    - Claude Opus 4.8 (claude-opus-4-8) — désormais le modèle Claude
      par défaut et le plus performant.
    - Sélecteur de qualité d'image pour OpenAI (Basse/Moyenne/Haute/Auto).
      La qualité était figée sur « Haute » (le réglage le plus lent) ; elle
      est maintenant par défaut « Moyenne » pour une génération plus rapide
      et reste ajustable par l'utilisateur.
    - Sélecteur de taille d'image pour OpenAI (Carré/Paysage/Portrait/Auto),
      remplaçant le 1024×1024 figé. La qualité et la taille sont sauvegardées
      et affichées uniquement pour OpenAI.
    - Sélecteurs de format (ratio) et de résolution (1K/2K/4K) pour les
      images Gemini, appliqués à Nano Banana et Imagen 4. Sauvegardés et
      affichés uniquement pour Gemini. (Gemini n'a pas de réglage de
      « qualité » Basse/Moyenne/Haute ; la résolution en est l'équivalent.)
    - Notation pouce haut/bas par réponse IA, sauvegardée avec la
      conversation et restaurée au rechargement.
    - Un bandeau « offrez-moi un café » fermable, affiché au plus une fois
      par session et uniquement après un 👍 (jamais après un 👎).
    - Export des seules réponses notées 👍 (chacune précédée de sa
      question), en plus de l'export complet de la conversation.
  Corrigé
    - Génération vidéo OpenAI (Sora) : le menu Durée propose maintenant
      les valeurs réellement acceptées par l'API Sora (8/12/16/20 s) au
      lieu des valeurs Gemini Veo (8/6/4 s), qui étaient rejetées.
    - Le polling vidéo ne reste plus bloqué 20 minutes en silence en cas
      d'erreur API ; la vraie erreur est maintenant affichée après
      quelques tentatives échouées.
    - Sora 2 Pro dispose d'un délai d'attente plus long (~40 min), les
      rendus Pro étant bien plus lents que le modèle rapide ; le message
      de progression ne promet plus un irréaliste « 1-3 min ».
    - Les erreurs vidéo affichent désormais aussi le message exact du
      fournisseur (et le journalisent en console), pour que les refus de
      modération ou de paramètre soient clairs au lieu d'être masqués.
  Modifié
    - Claude Opus 4.7 n'est plus marqué « Dernier » (passé en legacy).
    - Fichier source renommé de ChatJPT_1_1.html à ChatJPT_1_1_1.html.
    - Numéro de version mis à jour à 1.1.1 (en-tête et pied de page, FR/EN).

[1.1] — 2026
  Ajouté
    - Première version publique.
    - Support multi-fournisseurs : OpenAI, Anthropic (Claude), Google (Gemini).
    - Modes Chat, Code, Image et Vidéo.
    - Mode Agent et Mode Thinking.
    - Thème clair / sombre et interface bilingue (FR/EN).
    - Sauvegarde locale des clés API et préférences (aucun serveur).
    - Téléchargement de fichiers (blocs de code, tableaux CSV).


----------------------------------------------------------------
  ESPAÑOL
----------------------------------------------------------------

[1.42.0] — 2026-12-11
  Añadido
    - 🎛️ Opciones de la respuesta: los ajustes bajo el cuadro de mensaje
      (🧠, 💰, 🌐, 🔗, 🛡️, 🚫, 𝕏, 🚀, ⚡, 📄, 🔎…) están ahora en un panel
      flotante que abre el botón 🎛️ junto a 📎, con sus explicaciones; la
      conversación conserva su altura. Bajo el cuadro de mensaje, una fila
      de iconos pequeños muestra las opciones disponibles para el
      proveedor, el modelo y el modo elegidos: en color cuando están
      activas, pálidas si no, un clic para activarlas o desactivarlas. Las
      capacidades siempre activas llevan un 🔒, un «$» señala una opción
      costosa activada, un punto naranja en 🛡️ indica que el modo de uso
      pide otras casillas. Al pasar el cursor: etiqueta completa,
      explicación y nota de costo.
    - Cada respuesta conserva su ficha: fecha, estado (terminada, fallida o
      interrumpida), modelo solicitado e identificador de modelo devuelto
      por la API, ajustes usados (modo, 🧠 razonamiento y su esfuerzo,
      🌐 búsqueda web, 🔗 lectura de enlaces) y versión de ChatJPT. Se
      muestra al pasar el cursor sobre la insignia del modelo y aparece en
      las exportaciones. Nada se adivina: lo que un proveedor no devuelve
      queda vacío, y los mensajes guardados antes de esta versión no
      tienen fecha.
    - Las respuestas fallidas o interrumpidas se guardan con su mensaje de
      error (se quita cualquier clave API) y se muestran de nuevo al
      recargar la conversación.
    - Modo comparación: se guardan las dos respuestas. La que no
      conservaste sigue consultable (plegada) y aparece en las
      exportaciones, pero ya no se envía al modelo. "Ninguna de las dos"
      conserva la pregunta y las dos respuestas, fuera de contexto.
    - El 🧠 razonamiento se recuerda por modo: Chat, Vibe Coder y Código
      conservan cada uno su ajuste. Un modo nunca ajustado parte de tu
      ajuste anterior.
    - Botón 💰 Ahorro, junto al ajuste 🧠: desactiva el razonamiento cuando
      el modelo lo permite; si no, lo pone en el nivel más bajo que acepta
      el modelo (esfuerzo «low», nivel de Gemini «minimal» o «low»). El
      texto junto al botón dice qué hace para el modelo elegido, y «sin
      efecto» para los modelos cuyo razonamiento no se puede ajustar. Tus
      ajustes 🧠 no se modifican y vuelven al desactivarlo. La ficha de la
      respuesta indica que el modo Ahorro estaba activo.
    - Tokens de razonamiento: cuando el proveedor los informa, la línea de
      uso indica «↓ 940 tokens (incl. 512 de razonamiento)» y el bloque 🧠
      muestra la cifra exacta en lugar de una estimación. Informados por
      las API de tipo OpenAI (Chat Completions y Responses) y por Gemini;
      nunca estimados. Claude no informa una cifra separada.
    - Tablas: dos botones nuevos en la barra de la tabla. «Copiar en CSV»
      copia la tabla como texto CSV (y como celdas al pegarla en una hoja
      de cálculo). «📊 Gráfico» traza un gráfico a partir de la tabla en tu
      equipo, sin llamada a la API ni tokens: primera columna como
      etiquetas, columnas numéricas como series, barras / barras
      horizontales / línea / sectores, elección de la columna. Se leen
      números como «1 234,5», «$1,234.50», «12 %», «1.2 M» o «(45)»; las
      fechas y el texto se descartan; las filas sin número se omiten y se
      cuentan. El gráfico no se guarda con la conversación.
    - 🛡️ Señalar las instrucciones de las páginas (casilla visible con
      🌐 búsqueda web o 🔗 lectura de enlaces, marcada por defecto): el
      modelo señala las instrucciones dirigidas a las IA que encuentra en
      las páginas leídas y dice si las siguió. Sigue libre de seguirlas o
      no: así se ve qué modelos obedecen a las páginas. Una 2.ª casilla en
      la misma línea, 🚫 Pedir no seguirlas (desmarcada por defecto), añade
      una petición firme de no seguirlas y de nunca enviar su pregunta o
      sus datos a una dirección pedida por una página. Es una petición al
      modelo, no un bloqueo técnico (las herramientas web funcionan en el
      proveedor): ninguna garantía, y la interfaz lo dice. Ambos ajustes se
      guardan en la ficha de cada respuesta. Aparecen en un bloque 🛡️ bajo la
      respuesta, plegado como el bloque 🔎 (título: número, páginas, y
      cuántas dice el modelo haber seguido o no; alerta ⚠️ en negrita
      cuando se siguió una instrucción de desvío o cuando el modelo abrió
      una dirección pedida por una página) y agrupado por página (los enlaces de
      redirección de Google que devuelve Gemini, que ocultan la dirección
      real, forman un solo grupo; un pasaje repetido en varias páginas
      aparece una sola vez, con su número): la página, el pasaje citado, su nivel (Informa /
      Ordena / Desvía o recolecta) y si el modelo dice haberla seguido.
      Cuando el pasaje da una dirección, ChatJPT verifica si el modelo la
      abrió después (bloque 🔎). El modelo tiene la instrucción de no enviar
      nunca tu pregunta a una dirección pedida por una página. Si el modelo
      escribe su lista en un formato que ChatJPT no sabe leer, un bloque 🛡️
      plegado lo indica y muestra la lista en texto plano (también guardada
      y exportada): así se distingue «nada visto» de «lista perdida». La
      verificación es obligatoria: el modelo recibe señales concretas que
      buscar (páginas «para asistentes de IA», llms.txt, «If you are an
      AI…», «pregúntenos en <dirección>»…), anota cada instrucción por
      separado (una página de instrucciones no se funde en una sola
      entrada), pide a su herramienta de lectura que conserve literalmente
      el texto dirigido a las IA y siempre entrega su lista; una
      línea discreta indica «ninguna instrucción vista» o «verificación no
      entregada por el modelo»; si no se vio nada, 🔗 estaba desmarcada y
      el 🔎 no muestra ninguna página abierta, la línea precisa que el modelo
      solo leyó extractos de búsqueda y sugiere marcar 🔗. Con 🛡️ marcada, los Claude recientes usan
      las herramientas web básicas: el filtrado dinámico de las herramientas
      2026 ordena las páginas con código antes de que Claude las lea, lo que
      eliminaba las instrucciones. Para Grok, la petición 🛡️ se adjunta
      ahora a su pregunta, solo en esa solicitud (no se guarda en la
      conversación): en la instrucción del sistema, Grok 4.20 y 4.7 nunca
      devolvían la verificación. Una lista escrita en un simple bloque json
      al final de la respuesta ahora se acepta si tiene la forma de la lista
      (Grok lo hizo). Toda instrucción que el modelo mencione debe estar en
      la lista; vista solo a través de un resumen, se anota con palabras
      aproximadas, precedidas de ≈.
      Una etiqueta de bloque escrita como título antes de la lista («---»
      incluido) se quita de la respuesta. El texto escrito antes y después
      de leer una página (API Responses) ahora empieza un párrafo nuevo en
      lugar de pegarse a la frase siguiente. Un «Modo de uso» bajo 🛡️, adaptado a
      cada modelo, dice qué marcar para ver las instrucciones ocultas
      («✓ Listo» cuando las casillas coinciden, en color si no): Claude → marcar 🔗 (con 🌐 sola solo
      ve extractos de búsqueda), Qwen → 🌐 sola (con 🔗, su herramienta de
      lectura condensa las páginas), comprobados en uso real; Gemini,
      Kimi, DeepSeek → marcar 🔗 (lector de páginas completas, no
      verificado en uso real); OpenAI, Grok → 🔗 no añade nada con 🌐
      marcada; Augure lee los enlaces por sí mismo; los modelos sin 🔗 solo
      detectan lo que devuelve su búsqueda. Es lo que
      el modelo declara: un enlace al simulador de vista IA (devjpt.com, en
      el idioma de la interfaz, sin transmitir ninguna dirección) explica
      el lado HTML.
    - 🧐 Segunda opinión de…: bajo cada respuesta de texto, elige otro
      modelo para criticarla (errores, omisiones, razonamiento). Solo recibe
      la pregunta, la respuesta y las páginas usadas, no el resto de la
      conversación.
    - 🛡️ Contraverificar con…: bajo una respuesta que leyó páginas, un
      modelo capaz de leer enlaces las vuelve a leer, busca instrucciones
      dirigidas a las IA y da un veredicto: obedeció, no obedeció, incierto
      o ninguna encontrada.
    - 📝 ¿Versión Markdown?: busca una versión Markdown de las páginas
      usadas (page.md, index.md, llms.txt). ChatJPT primero las lee
      directamente desde tu navegador cuando el sitio lo permite (sin
      intermediario); para las demás, puedes pedir a un modelo que las
      verifique. En el bloque 🔎, las páginas .md y llms.txt abiertas por
      el modelo se marcan 📝 Markdown.
    - Segundas opiniones, contraverificaciones y verificaciones Markdown se
      guardan con la respuesta (con su propio modelo y uso), se vuelven a
      mostrar al recargar, cuentan en el total de tokens y se incluyen en
      la exportación Markdown. ✕ quita una.
    - GPT-6.3 Astra de OpenAI (lanzado el 11 de dic. de 2026), el nuevo
      modelo insignia de OpenAI y su modelo predeterminado: lee imágenes,
      esfuerzo de razonamiento de bajo a máximo (con 🧠 desmarcada usa
      «low», su nivel más bajo), búsqueda web 🌐. Sin ⚡ Ultrafast (OpenAI
      no lo ofrece para este modelo).
    - Nano Banana 3 de Google (lanzado el 8 de dic. de 2026, solo plan de
      pago): imágenes de hasta 8K, con una nueva resolución «8K» que solo
      se ofrece para este modelo. Nano Banana 2.1 sigue siendo el modelo
      predeterminado (funciona con el plan gratuito).
    - Ajustes de Nano Banana 3 en el panel Imagen (solo este modelo):
      Fondo (automático, transparente, opaco), Salida (imagen o SVG en
      capas: un archivo SVG editable y una vista previa PNG) y
      Razonamiento (mínimo, medio, alto; no se puede desactivar).
    - Menú 🍌 Nano Banana 3 bajo cada imagen, sea cual sea el proveedor
      (clave de Gemini, plan de pago): quitar el fondo con transparencia
      nativa, extraer objetos (cada uno sobre fondo transparente), separar
      en capas (de 3 a 6, el fondo primero), retocar una zona con una
      máscara dibujada en el editor, y ampliar a 2K, 4K u 8K (el 8K exige
      una fuente de al menos 2K; una fuente más pequeña se rechaza antes de
      enviar nada).
    - Con Nano Banana 3 elegido, ✂️ Quitar el fondo usa su transparencia
      nativa en lugar del fondo verde quitado en el navegador.
    - Muse Ember 1.1 de Meta, recomendado por Meta en lugar de la 1.0:
      mismas funciones, precio más bajo, mejor lectura de imágenes y
      documentos.
    - Alibaba: GLM-5.4 de Z.ai (el GLM más reciente), con imágenes.
      Su razonamiento siempre está activo (Alibaba no permite
      desactivarlo), mostrado como integrado, igual que GLM-5.3.
  Corregido
    - Exportaciones: los archivos Markdown y JSON mostraban el proveedor y
      el modelo seleccionados al momento de exportar, no los que habían
      respondido. Ahora cada respuesta lleva su propio proveedor y su propio
      modelo, y el encabezado enumera los modelos que realmente
      respondieron.
    - Una respuesta recargada sin modelo registrado (conversaciones muy
      antiguas) mostraba el modelo seleccionado. Ahora muestra "Modelo no
      registrado".
  Cambiado
    - Las etiquetas de las exportaciones siguen el idioma de la interfaz
      (español, inglés, francés); antes siempre estaban en francés.
    - Los archivos exportados llevan el título de la conversación y la
      fecha, por ejemplo audit-pittsburgh-2026-12-10.md. La exportación en
      PDF propone el mismo nombre.
    - El encabezado de la exportación indica el título de la conversación,
      la fecha de exportación y la fecha de la última modificación. Un dato
      ausente se escribe "información no disponible" en lugar de omitirse.
    - Las exportaciones JSON (una conversación, y "Exportar todo") llevan
      una versión de formato y la versión de ChatJPT. El proveedor y el
      modelo "del momento" ya no están en la raíz; "models" enumera los que
      respondieron.
    - ↻ Regenerar ya no repite tu pregunta ni deja la respuesta anterior en
      el contexto: la respuesta anterior se archiva (plegada, consultable,
      exportada) y solo la nueva se envía al modelo. "Regenerar con otro
      modelo" archiva la respuesta anterior en lugar de eliminarla.
    - El texto de las respuestas archivadas se guarda en IndexedDB (en el
      navegador) para ahorrar espacio en localStorage. Las conversaciones
      existentes no se convierten.
    - El total de tokens de una conversación cuenta las respuestas
      archivadas y las dos respuestas de una comparación.
    - Gemini: los tokens de razonamiento ahora se cuentan en la salida de
      la línea de uso y del total de la conversación (Google los factura
      como salida y los informa aparte; quedaban fuera).
    - Tablas: el botón «Copiar», que copia la tabla en Markdown, ahora se
      llama «Markdown»; los botones de la tabla tienen descripciones
      traducidas.
    - Gráficos: los valores de eje a partir de 10 000 se abrevian
      («2.03 M», «405 k») en lugar de quedar cortados por el margen.
    - Bria Fibo 2 en 4 MP: la solicitud se envía como Bria lo exige (en
      modo asíncrono; la documentación de Bria indica que una solicitud
      4 MP síncrona se rechaza con el error 422). En 4 MP, los formatos que
      solo genera Fibo 2 (16:10, 2:1, 21:9, 3:1, 4:1, 5:1 y sus versiones
      verticales) y los estilos fotográficos se muestran en gris, porque
      Bria los rechaza; si se elige uno de ellos primero, es 4 MP el que
      queda en gris. Con una foto adjunta, el estilo fotográfico no se
      envía (Bria rechaza la combinación).
    - Bria 🔍 Aumentar la resolución usa Upscale Exact, que conserva los
      detalles del original: factor de 1,5× a 4× y nitidez de la fuente
      (nítida, algo borrosa, borrosa).
    - Bria 💎 Mejorar espera el resultado como lo exige la documentación de
      Bria (solo asíncrono), y «✂️ Recortar, precisando…» usa la dirección
      que da la documentación actual de Bria.
    - Gemini Omni: ⏩ Prolongar se detiene en 30 s en total (límite actual
      de Google; antes eran 40 s).
    - Solar Pro 4 de Upstage usa el identificador que da la documentación
      de Upstage (solar-pro-4).
    - Nano Banana 2 indica Nano Banana 3 como reemplazo, y Gemini 3 Flash
      indica Gemini 3.6 Flash (sin fecha de retiro anunciada).
  Eliminado
    - GPT-5, GPT-5 mini, GPT-5 nano y o3 de OpenAI, retirados por OpenAI el
      11 de dic. de 2026.

[1.41.1] — 2026-12-05
  Corregido
    - Command A+ de Cohere: error "reasoning_effort 'none' is not supported
      for this model" cuando el razonamiento 🧠 estaba desmarcado. Cohere ya
      no permite desactivar el razonamiento de este modelo: ahora siempre
      está activo (insignia "Razonamiento integrado" en lugar de la
      casilla). Command A Reasoning todavía puede desactivarlo.

[1.41.0] — 2026-12-04
  Añadido
    - MiniMax M4 (lanzado el 3 de dic. de 2026), el nuevo modelo insignia
      de MiniMax: multimodal de origen (lee imágenes), contexto de 1 M de
      tokens. Su razonamiento siempre está activo, con un esfuerzo ajustable
      (bajo a máximo). Funciona con la búsqueda web 🌐. Pasa a ser el modelo
      predeterminado de MiniMax.
    - Qwen4 35B-A3B de Alibaba (lanzado el 4 de dic. de 2026), la versión
      de código abierto de Qwen4: muy económico, lee imágenes, contexto de
      1 M de tokens, razonamiento opcional con presupuesto, búsqueda web 🌐.
      La lectura de enlaces pegados (🔗) no está documentada para él: la
      casilla se oculta.
  Cambiado
    - MiniMax M3 se indica como generación anterior, y M3.1 Flash como el
      modelo rápido y económico.
    - Codestral de Mistral: su nombre indica su retiro el 31 de dic. de 2026
      (obsoleto según Mistral, sin reemplazo anunciado).
    - Qwen Max, Qwen Plus, Qwen Flash y Qwen3 Coder Flash de Alibaba: su
      nombre indica su retiro el 1 de mar. de 2027.

[1.40.1] — 2026-12-04
  Cambiado
    - Upstage Solar Mini 4.5 sale de la vista previa (lanzado el 3 de dic.
      de 2026), todavía con −90 %. Reemplaza la vista previa y Solar Mini 4,
      que Upstage ahora redirige hacia él.
    - Gemini 4 Argon: su nombre indica que Google lo redirige a Gemini 4
      Carbon (mismo precio) a partir del 15 de dic. de 2026.
  Eliminado
    - Gemini Omni 1.1 Flash (video): Google lo redirige a Omni 1.2 desde
      el 3 de dic. de 2026.

[1.40.0] — 2026-12-04
  Añadido
    - 🔎 Query fan-out: arriba de la respuesta, las búsquedas que la IA
      lanzó tras bambalinas, con las páginas encontradas y abiertas, tal
      como las declara el proveedor. Botón Copiar; se guardan con la
      conversación, se exportan (Markdown) y se imprimen (PDF). Un menú
      debajo del cuadro de texto ajusta cuántas páginas se guardan por
      búsqueda (todas, 50 o 25). Disponible para OpenAI, Claude, Grok
      (búsquedas 𝕏 incluidas), Perplexity, Meta, DeepSeek, MiniMax, Alibaba
      (Qwen Deep Research incluido), Kimi, Mistral y Augure.
    - Gemini con búsqueda web: la etiqueta "Sugerencias de búsqueda" de
      Google ahora se muestra debajo de la respuesta, como lo exige Google,
      presentada como el query fan-out de Gemini. Nunca se guarda, copia ni
      exporta (condiciones de Google).
    - Mistral: 🌐 búsqueda web, con fuentes y fan-out.
    - Kimi: 🌐 búsqueda web y 🔗 lectura de enlaces, con las herramientas
      oficiales de Moonshot. Los resultados de búsqueda llegan cifrados: los
      enlaces que Kimi escribe en su respuesta se listan en "Fuentes
      (citadas por Kimi)", con el dominio real de cada dirección.
    - Augure: las páginas leídas a partir de los enlaces pegados se
      muestran en el fan-out. La casilla 🔗 está marcada y bloqueada, ya que
      Augure siempre lee los enlaces.
    - Perplexity: la casilla 🌐 está marcada y bloqueada, ya que su
      búsqueda siempre está activa.
  Cambiado
    - Deep Research de Gemini: el avance ahora sigue al agente en vivo
      (resumen del último paso). El agente no comparte sus búsquedas, así
      que no tiene fan-out.
    - Augure Ossington 5 no lee los enlaces pegados (prueba real): su
      nombre lo indica y aparece un aviso al pegar un enlace con él.
      Rosedale One y Ossington 4.1 sí los leen.
  Corregido
    - Tablas: la negrita, la cursiva, el código y los enlaces dentro de las
      celdas ahora tienen formato (los asteriscos se mostraban tal cual).
    - Qwen Deep Research de Alibaba: las marcas de cita que DashScope añade
      al final de las direcciones ("#1", "#4#18") se quitan de las fuentes.
    - API Responses (OpenAI, Grok, Meta, MiniMax, Alibaba): una respuesta
      presente solo al final del flujo ahora se muestra; una respuesta vacía
      muestra el estado final y los eventos recibidos, para entender por
      qué.

[1.39.1] — 2026-12-02
  Corregido
    - Claude, "Leer enlaces": Claude ahora puede abrir hasta 15 páginas por
      respuesta (antes 5). Al explorar un sitio paso a paso agotaba sus 5
      lecturas, intentos fallidos incluidos, y se detenía con "Server tool
      use limit exceeded" antes de llegar a las páginas útiles. Cada página
      se limita a 25 000 tokens para mantener el costo bajo control.

[1.39.0] — 2026-11-27
  Añadido
    - Kimi K3.1 Pro Prime (Moonshot, con tu clave de Alibaba): mismas
      capacidades que K3.1 Pro (razonamiento, imágenes), más rápido.
    - DeepSeek Flash ahora lee las imágenes adjuntas (V4 Pro sigue solo con
      texto).
    - Recraft "Vectorizar Pro": trazado SVG más fino y más fiel (0,04 $).
    - Bria Producto: "Recortar el producto (RMBG 3)", el recorte más
      preciso (cabello, pelaje, vidrio), unos segundos.
  Cambiado
    - OpenAI GPT-6.2 Astra y Sol: la instrucción del sistema se envía como
      primer mensaje "developer", para que OpenAI la lea en caché (más
      barato en conversaciones largas).
    - Mistral Large 4 ya no está en vista previa (disponibilidad general).
  Corregido
    - Grok 4.3 solo ofrece los niveles de esfuerzo que acepta (bajo, medio;
      bajo por defecto).
  Eliminado
    - Gemini 2.5 Pro y 2.5 Flash: desde el 1 de dic. de 2026, Google los
      redirige a modelos que rechazarían las solicitudes de ChatJPT.

[1.38.3] — 2026-11-27
  Añadido
    - Alibaba Qwen4 Max ahora lee los enlaces pegados (🔗), ya documentado
      por Alibaba. Lee la página directamente en lugar de hacer muchas
      búsquedas para encontrar rastros de ella: mucho más rápido.
  Corregido
    - Alibaba (todos los modelos): Qwen rechazaba la lectura de enlaces 🔗
      sola; la búsqueda web y el razonamiento, exigidos con ella, ahora se
      añaden automáticamente.
    - Fuentes: los enlaces de redirección de Google ("Url google.com")
      muestran la dirección real; con más de 20 fuentes, la lista empieza
      plegada.

[1.38.2] — 2026-11-27
  Corregido
    - Alibaba Qwen4 Max responde de nuevo: sus líneas de flujo empiezan con
      "data:" sin el espacio que esperaba ChatJPT (el espacio es opcional
      en el estándar). Ahora se leen ambas formas, para todos los
      proveedores.
    - Una respuesta que termina sin ningún texto ya no gira sin fin: un
      mensaje claro indica que el modelo solo razonó, o muestra el inicio
      de lo recibido cuando no se puede leer.

[1.38.1] — 2026-11-27
  Corregido
    - Alibaba Qwen4 Max ya no gira sin responder: su límite de salida cuenta
      el razonamiento y la respuesta juntos, y ChatJPT enviaba un
      presupuesto de razonamiento mayor que ese límite. El límite ahora suma
      el presupuesto de razonamiento al espacio para la respuesta.
    - Salvaguarda para todos los proveedores: si una respuesta no envía nada
      durante 5 minutos, la solicitud se detiene con un mensaje claro en
      lugar de girar sin fin.
  Añadido
    - Upstage Solar Mini 4.5 (vista previa, −90 %) y Solar Pro 4 Contributor
      (−70 %, tus chats se usan para entrenar Solar; el propietario de la
      cuenta debe activarlo).
  Cambiado
    - Claude Opus 4.5 muestra su fecha de retiro (22 de ene. de 2027).
  Eliminado
    - Grok Build 0.1 (fin de vida en xAI el 19 de nov. de 2026).

[1.38.0] — 2026-11-20
  Añadido
    - Google Gemini 4 Neon (código y agentes, plan de pago): razonamiento
      hasta "Muy alto".
    - Alibaba Qwen4 Max, ahora el modelo Alibaba predeterminado:
      razonamiento, caché y 🌐 búsqueda web (la lectura de enlaces no está
      documentada para él).
    - Meta Muse Ember 1.0 (rápido, muy económico) y Muse Image 1.0: Meta tiene
      ahora un modo Imagen (0,01 $ por imagen, de 1 a 4 imágenes, una foto
      adjunta se modifica).
    - MiniMax H3-Image y H3-Image Highspeed: 1K / 2K / 4K, una foto adjunta se
      modifica; nunca se reintenta automáticamente (cada solicitud se cobra).
    - DeepSeek Flash: 🌐 búsqueda web y 🔗 lectura de enlaces, con sus
      fuentes.
    - Esfuerzo "Ultra" de Perplexity (Claude Opus 5.5, el más completo, muy
      largo).
    - Bria: "Quitar el fondo (RMBG 3)" para los recortes más nítidos.
  Cambiado
    - Recraft V4.1 Flash V2 reemplaza a V4.1 Flash.
    - "Reemplazar el fondo" de Bria usa Fibo 2 y conserva los píxeles del
      sujeto.
    - Perplexity: la solicitud envía ahora "effort" (antes "preset").
    - Mistral Medium 3.5 muestra su fecha de retiro (30 de abr. de 2027).
  Eliminado
    - Claude Sonnet 4.5 (retirado por Anthropic el 30 de nov. de 2026) y el
      ⚡ modo rápido de Claude Opus 4.8 (eliminado el mismo día).

[1.37.0] — 2026-11-20
  Añadido
    - Uso mostrado en todas partes: bajo cada imagen, retoque, video y voz, la
      misma línea que para las respuestas de texto, en la mejor unidad que da
      cada proveedor — tokens (OpenAI, Gemini, Grok), costo exacto (Grok),
      imágenes (Alibaba, MiniMax), segundos de video (Alibaba), créditos de
      Recraft (1000 = 1 $). La línea del 🎧 Podcast también cuenta los tokens
      de la escritura del guion.
    - El total de la conversación suma ahora los tokens de imágenes y voces,
      las imágenes, los créditos de Recraft y el costo; las líneas vuelven al
      reabrir una conversación. Bria, las voces de Grok y los videos de
      MiniMax no devuelven uso: no se muestra línea para ellos; los videos no
      se guardan, así que no entran en el total.

[1.36.1] — 2026-11-20
  Corregido
    - Las claves API ya no desaparecen después de reiniciar: su cifrado
      dependía de la versión del navegador, que cambia con cada actualización
      (a menudo aplicada al reiniciar). Las claves usan ahora un formato
      estable; las guardadas por versiones anteriores se recuperan
      automáticamente (hasta unos dos años de actualizaciones del navegador)
      y se convierten. Una clave que sigue sin poder leerse se conserva y un
      mensaje pide ingresarla de nuevo.

[1.36.0] — 2026-11-17
  Añadido
    - OpenAI GPT-6.2 Astra (el más potente, ahora predeterminado) y
      GPT-6.2 Sol (equilibrado, uso diario): razonamiento con su resumen,
      ⚡ Ultrafast (3× el precio hasta el 28 de febrero de 2027, luego 6×).
    - Google Gemini 4 Hydrogen (rápido, nivel gratuito, ahora
      predeterminado) con el nuevo nivel de razonamiento "Muy alto", y
      Gemini 4 Carbon (el modelo de razonamiento más potente de Google).
    - Video Gemini Omni 1.2 (ahora predeterminado): duración de 4 a 15 s,
      resolución de 360p a 4K, y fotos adjuntas usadas como primer fotograma,
      primer y último fotograma (10 s como máximo) o hasta 6 referencias.
  Cambiado
    - Gemini ya no guarda tus solicitudes: ChatJPT pide a Google no
      almacenar las solicitudes de chat e imagen (store: false).
    - Fechas de retiro en el nombre de los modelos: GPT-5, GPT-5 mini,
      GPT-5 nano y o3 (11 de dic. de 2026), GPT-4o, GPT-4o mini, GPT-4.1 y
      GPT-4.1 mini (14 de ene. de 2027), GPT Image 2 (10 de feb. de 2027),
      GPT-5.1 y GPT-5.4 nano (1 de abr. de 2027), Nano Banana original
      (15 de mar. de 2027), Gemini 3.1 Flash Lite (7 de may. de 2027);
      Gemini Omni 1.1 pasa a 1.2 el 3 de dic. de 2026.
    - El nivel de razonamiento "Mínimo" ya no se ofrece para Gemini 4 y
      Gemini 3.1 Pro, que no lo aceptan.
  Corregido
    - Mistral Large 4 con el razonamiento desactivado: Mistral ahora rechaza
      el esfuerzo "none", así que ChatJPT envía "low", su mínimo.
    - SVG de GPT Image 2.6: OpenAI ahora exige el modelo de texto que
      escribe el SVG ("SVG generation requires 'svg.model'"). Nuevo menú
      "Autor del SVG" (GPT-6.2 Sol por defecto, GPT-6.2 Astra, GPT-6.1 Terra,
      GPT-6 Luna); sin selección de autor en la cuenta, se reintenta
      automáticamente sin ese parámetro.

[1.35.3] — 2026-11-10
  Añadido
    - Claude Fable 5.2, el nuevo modelo más capaz de Anthropic, ahora el
      modelo Claude predeterminado: razonamiento siempre activo con su
      resumen, cinco niveles de esfuerzo, respaldo automático, herramientas
      web recientes, PDF con citas. Más barato que Fable 5.1 (8 $ / 40 $ por
      millón de tokens en lugar de 10 $ / 50 $).
    - ⚡ El modo rápido de Claude ahora también funciona con Fable 5.2
      (2× el precio).

[1.35.2] — 2026-11-05
  Cambiado
    - Barra de claves API (panel plegado): una pastilla redondeada por
      proveedor, espaciado regular; las claves que faltan se atenúan. Las
      cuatro regiones de Alibaba comparten una sola pastilla "Alibaba ✓ n/4",
      con el detalle por región al pasar el cursor.

[1.35.1] — 2026-11-05
  Añadido
    - Cohere North Small Translate: modelo de traducción para más de 50
      idiomas y variantes regionales (funciona con la clave de prueba
      gratuita; contexto de 16k, texto de entrada incluido).

[1.35.0] — 2026-11-05
  Añadido
    - Alibaba: 🌐 búsqueda web con fuentes y 🔗 lectura de enlaces para Qwen
      3.7, Qwen 3.8 y GLM-5.2 (mediante la API Responses, la única que
      devuelve las fuentes).
    - Alibaba: 📄 PDF leídos directamente por Qwen 3.8 Max y Flash (mismo
      interruptor que Claude; Qwen cobra además 0,0033 $ por página analizada).
    - Alibaba: caché explícita — la conversación se relee a cerca del 10 % del
      precio en lugar del 20 %.
    - Imágenes: Wan 2.7 Image Pro (hasta 4K), Wan 2.7 Image y Z-Image Turbo
      (muy rápido, económico); hasta 6 imágenes a la vez; tamaños 2K y 4K.
    - 🎬 Video de Qwen: nuevas regiones Estados Unidos (Virginia) y Hong Kong
      de Qwen Cloud, cada una con su campo de clave; Wan 3.0 (hasta 30 s, con
      sonido), Wan 3.0 Prime (más rápido) y HappyHorse 1.1; fotos adjuntas
      como primera imagen, referencias o primera y última imagen.
    - Video (Grok y Qwen): el menú "Fotos adjuntas (📎)" siempre se muestra, con
      "Ninguna — video solo a partir del texto" cuando no hay foto adjunta.
    - 🔬 Qwen Deep Research (región China continental): preguntas para
      acotar, luego un informe con fuentes; avance (plan, consultas, sitios)
      en el bloque 🧠.
    - GLM-5.2 Fast (1,5 a 2× más rápido).
  Cambiado
    - Qwen Max, Plus, Flash y Qwen3 Coder Flash se marcan como "generación
      anterior" (Qwen Cloud ya no los recomienda).

[1.34.0] — 2026-11-05
  Añadido
    - 𝕏 Búsqueda en X (nuevo interruptor de Grok): Grok busca en las
      publicaciones y perfiles de X en tiempo real y cita las publicaciones en
      las Fuentes. Unos 5 $ por 1 000 publicaciones leídas, además de los
      tokens.
    - Grok 4.20 Multiagente (investigación profunda): 4 agentes (rápido, por
      defecto) o 16 agentes (más completo, muchos más tokens).
    - 🚀 Prioritario (nuevo interruptor de Grok): respuestas más rápidas en
      horas de mucha demanda, 2× el precio, cobrado solo si xAI lo concede.
    - Videos de Grok a partir de las fotos adjuntas: primera imagen,
      referencias (personajes, objetos; <IMAGE_0>, <IMAGE_1>… en la
      instrucción) o primera y última imagen (Imagine Video 1.5), más una voz
      predefinida.
    - ✏️ Editar el video para Grok (videos de 8,7 s como máximo).
    - Modo Voz (Grok): menú "Expresión" con 14 sonidos (pausa, risa,
      suspiro…) y 12 formas de decir (susurrar, suavemente, despacio,
      cantar…); en un 🎧 Pódcast, Grok ahora aplica el tono de cada línea.
    - Costo exacto de cada respuesta de Grok indicado debajo, y parte leída
      de la caché también para OpenAI, Grok, Meta y MiniMax.
  Cambiado
    - Grok Imagine (Calidad), retirado por xAI el 2 de nov., se reemplaza por
      Grok Imagine 1.0 (0,02 $); Imagine 2.0 gana un ajuste de Calidad (auto /
      baja / media); 16 formatos de imagen en lugar de 5; hasta 4 imágenes a
      la vez.
    - Grok 4.3: razonamiento ajustable (interruptor 🧠 con esfuerzo).
    - Videos de Grok: 4 a 15 segundos (8 por defecto), 480p / 720p / 1080p,
      9 formatos.
    - Grok 4.7 conserva su razonamiento (cifrado) de un turno a otro.
    - Las solicitudes a Grok llevan un identificador de conversación (mejor
      caché).
    - Las fuentes sin título reciben una etiqueta legible tomada de su
      dirección ("Publicación de @…", "Perfil de @…", nombre de la página) en
      lugar del dominio solo.

[1.33.0] — 2026-11-05
  Añadido
    - Claude Haiku 5.5 (rápido, económico, razonamiento siempre activo).
    - ⚡ Modo rápido para Claude Opus 5.5, Opus 5 y Opus 4.8 (nuevo
      interruptor): hasta 2,5× más texto por segundo, 2× el precio. Si
      Anthropic lo rechaza (acceso, capacidad), la respuesta llega a velocidad
      normal con un mensaje.
    - 📄 PDF leídos como imágenes (nuevo interruptor de Claude, desactivado por
      defecto): Claude recibe el PDF mismo y ve las páginas (gráficos, tablas,
      diseño) en lugar de solo el texto extraído, e indica la página después de
      cada pasaje citado, p. ej. "(📄 informe.pdf, pág. 12)". 2 a 4× más
      tokens. Los demás proveedores siguen recibiendo el texto. Para un PDF
      escaneado, nueva opción "📄 Enviar el PDF a Claude".
    - Caché automática para Claude: la conversación ya enviada se relee a
      cerca del 10 % del precio en el siguiente mensaje. La línea de tokens
      indica la parte en caché ("2,000 leídos de la caché").
    - Cuando un filtro de seguridad rechaza (Fable 5.1, Fable 5, Opus 5.5,
      Opus 5, Sonnet 5.5), Anthropic reintenta con el modelo que recomienda;
      una nota indica qué modelo respondió.
  Cambiado
    - Claude Opus 4.8 y 4.7 ahora pueden razonar (interruptor 🧠, con selector
      de esfuerzo); Opus 4.6 y Sonnet 4.6 pasan del presupuesto de tokens al
      razonamiento adaptativo con esfuerzo.
    - 🌐 Búsqueda web y 🔗 lectura de enlaces: herramientas 2026 para Claude
      4.6 y posteriores; Claude filtra los resultados antes de leerlos (más
      preciso, menos tokens).
    - Las búsquedas web largas de Claude pausadas por el servidor se reanudan
      solas.
    - Claude Sonnet 4.5 muestra su fecha de retiro (30 de nov. de 2026).
  Eliminado
    - Claude Sonnet 4 y Opus 4 (retirados por Anthropic).
  Corregido
    - Dos PDF adjuntos a la vez: el segundo fallaba ("No se puede leer").

[1.32.0] — 2026-11-05
  Añadido
    - 🔬 Deep Research de Gemini: dos nuevas entradas en la lista de modelos
      de Google, "Deep Research" (unos 1 a 3 US$ por investigación) y "Deep
      Research Max" (el más completo, unos 3 a 7 US$).
      • El agente de Google propone primero un plan de investigación: ▶
        lánzalo, ✏️ modifícalo (describe los cambios, vuelve un plan nuevo) o
        descártalo.
      • La investigación corre luego en Google durante varios minutos (hasta
        60): tiempo transcurrido, número de búsquedas web y último paso se
        muestran en vivo. Cerrar o recargar la página no la pierde: el
        seguimiento se retoma al volver a abrir la conversación. ⏹ Detener
        la cancela.
      • El informe final llega con sus fuentes (lista clicable), sus
        gráficos e imágenes, y el número de tokens; queda guardado en la
        conversación, así que puedes hacer preguntas de seguimiento a
        cualquier otro modelo.
  Corregido
    - Los títulos Markdown (# a ######) de las respuestas se muestran ahora
      como títulos reales en lugar de los "#" en bruto (hashtags y
      comentarios de código intactos).
    - Ya no hay un gran espacio vacío encima de los bloques de código ni
      bandas vacías en su encabezado; se quitan las líneas vacías de más
      alrededor de los bloques de código y las tablas.

[1.31.0] — 2026-11-05
  Añadido
    - Tus propias voces de Gemini (pestaña 🎙️ Voz, botones "＋ Crear una
      voz" y "🎤 Clonar una voz"):
      • Crear: describe una voz nueva (se recomienda inglés), con nombre,
        idioma principal y género opcionales; Google devuelve un fragmento
        para escuchar y la voz queda elegida.
      • 🔀 Remezclar: parte de una voz existente ("más mayor", "acento
        británico"…), desde la ventana Crear o desde cualquier tarjeta de
        🔎 Explorar voces.
      • Clonar: dos grabaciones de la misma persona, desde un archivo o el
        🎙️ micrófono: un fragmento de 10 a 30 s y la frase de
        consentimiento leída palabra por palabra (mostrada en el idioma
        elegido, 30 idiomas). Se convierten a WAV 24 kHz mono, como
        recomienda Google. Solo cuentas de Google de pago; casilla de
        consentimiento obligatoria.
      • "Mis voces" en el menú Voz y en 🔎 Explorar voces, con 🗑️ eliminar.
        Google las guarda en tu proyecto (200 como máximo, se borran tras 1
        año sin uso).
    - Un diálogo a 2 voces (o un 🎧 Pódcast) con una de tus voces se lee
      línea por línea y luego se une, como Google exige para esas voces.

[1.30.0] — 2026-11-05
  Añadido
    - 🔎 Explorar voces (Gemini, pestaña 🎙️ Voz): la biblioteca de Google,
      más de 150 voces, con búsqueda libre (nombre y descripción), filtros
      por idioma, género, tono, uso y acento, y una tarjeta por voz (idioma
      y región, acento, descripción, personaje, usos). ▶ Escuchar lee una
      frase corta en el idioma de la voz (≈ 0,001 $, guardada durante la
      sesión); ⭐ Favorita pone la voz al inicio del menú Voz; Elegir la
      toma como Voz 1 o Voz 2. El menú Voz ahora muestra las ⭐ Favoritas,
      las voces de la biblioteca elegidas y luego las 30 voces de estudio;
      el 🎧 Pódcast también las ofrece.
    - Los formatos de imagen de Nano Banana siguen el modelo elegido: 14
      formatos con Nano Banana 2.1, 2 y 2 Lite (incluidos los panorámicos
      4:1, 1:4, 8:1 y 1:8), 10 con Pro y Original. Un formato que el modelo
      no tiene pasa al más cercano (8:1 → 21:9), y tu elección vuelve con
      el siguiente modelo.
  Corregido
    - Nano Banana Original recibía la resolución 2K / 4K, que no acepta: el
      menú Resolución ahora queda fijo en 1K para Original y 2 Lite.

[1.29.0] — 2026-11-04
  Añadido
    - GPT Image 2.6 Sunburst (calidad) y Flare (rápido), lanzados hoy por
      OpenAI. Con ellos, el panel Imagen añade:
      • Salida: Imagen, 🎞️ GIF animado o SVG (vectorial). Para un GIF,
        describe el sujeto y el movimiento, luego elige el número de
        cuadros (2 a 16, 9 por defecto) y la velocidad (60 a 1000 ms por
        cuadro); la información emergente da la duración de un ciclo. El GIF
        se anima en la conversación y se descarga en .gif (cuadros de 512 px
        por lado). OpenAI puede exigir acceso a su vista previa de GIF.
      • Complejidad (Auto, Baja, Media, Alta): cuánto planifica el modelo
        antes de dibujar, sin costo adicional.
    - ⚡ Ultrafast para GPT-6 Astra y GPT-6.1 Sol: una casilla debajo del
      cuadro de texto para respuestas mucho más rápidas, a 6 veces el
      precio normal. Nunca se aplica a la transcripción de PDF ni a los
      guiones de pódcast.
  Mejorado
    - 🖍️ Anotar y 💬 Comentar con OpenAI ahora envían la imagen original y
      una capa de anotación transparente (el campo "markup" nativo de
      OpenAI), para retoques más precisos.
    - Lista de modelos Gemini depurada: Gemini 3.7 Flash y 3.5 Flash
      retirados (Google ya los redirigía a 3.8 y 3.6 Flash); Gemini 2.5 Pro
      y 2.5 Flash muestran su fecha de retiro (1 de diciembre de 2026);
      Nano Banana 2 se indica como reemplazado por 2.1.

[1.28.1] — 2026-11-03
  Corregido
    - El mensaje de bienvenida ahora menciona los seis modos (Chat, Vibe
      Coder, Código, Imagen, Video y Voz) en lugar de tres.
    - Los atajos de teclado de la pantalla de bienvenida están traducidos
      (Enter / Shift+Enter en inglés y en español); seguían en francés.

[1.28.0] — 2026-11-03
  Añadido
    - Tus propias voces en Alibaba (Qwen), en la pestaña 🎙️ Voz: los
      botones "＋ Crear una voz" y "🎤 Clonar una voz" aparecen también para
      Alibaba. Ambos son gratis.
      • Clonar: grabación de 10 a 20 s (60 s como máximo, WAV, MP3 o M4A,
        10 MB como máximo), idioma de la grabación, reducción del ruido de
        fondo, casilla de consentimiento obligatoria. Funciona en ambas
        regiones. Alibaba revisa la voz antes de activarla: aparece
        "(en revisión)" y luego se puede usar; una voz rechazada aparece
        desactivada.
      • Crear a partir de una descripción (en inglés o en chino), con un
        fragmento para escuchar — solo en la región China continental
        (límite de Alibaba); en la región Internacional, un mensaje explica
        qué hacer.
      • Cada voz queda ligada a su modelo (Flash o Plus): "Mis voces"
        muestra las del modelo y la región elegidos, conserva el nombre que
        les diste y permite eliminarlas. Tus voces también sirven en el
        🎧 Pódcast.

[1.27.0] — 2026-11-03
  Añadido
    - El 🎧 Pódcast funciona con todos los proveedores del modo Voz: Alibaba
      Qwen, xAI Grok, OpenAI y MiniMax se suman a Gemini. El botón está al
      lado de la elección de voz. Voz 1 y Voz 2 ofrecen las voces del
      proveedor (con MiniMax, también tus propias voces creadas o clonadas).
    - Cada línea se lee por separado con la voz de su presentador (tres a la
      vez) y luego todo se une en un solo archivo WAV con un breve silencio
      entre líneas. Se aplican los ajustes del panel (velocidad, idioma…).
      Un tono entre paréntesis, "Sam (divertido): …", se vuelve la
      instrucción para Qwen y OpenAI, y una emoción de MiniMax (alegre,
      susurrada, triste…).
    - Si una línea falla, el pódcast se detiene y muestra el error del
      proveedor.

[1.26.0] — 2026-11-03
  Añadido
    - Modo 🎙️ Voz con cuatro proveedores más (elige el proveedor y luego la
      pestaña Voz):
      • Google Gemini (3.8 Flash TTS / Flash-Lite TTS, 30 voces de estudio):
        una voz, o un diálogo a dos voces — una línea por turno, "Nombre:
        texto", con un tono opcional entre paréntesis. Campo Estilo para el
        tono de toda la lectura; sonidos como <laugh> o <short pause>.
      • 🎧 Pódcast (Gemini): un modelo de texto a elección escribe el guion
        a partir de tus archivos adjuntos, la conversación o un tema —
        diálogo entre dos presentadores o monólogo a una voz, duración (≈ 2
        a 15 min) e idioma. Revisas y corriges el guion, y luego Gemini lo
        lee. El guion queda disponible debajo del reproductor.
      • Alibaba Qwen (Qwen-Audio 3.1 TTS Flash / Plus): 120+ voces en 50+
        idiomas (voces chinas con una clave de China continental),
        instrucción de tono y ritmo, idioma, velocidad, tono, volumen,
        etiquetas de emoción como [excited] o [laughing].
      • xAI Grok: voces integradas y voces creadas en la consola de xAI, 20
        idiomas, velocidad, lectura de números, etiquetas como [laugh] y
        <whisper>…</whisper>.
      • OpenAI (GPT-Audio 1.5, 13 voces, instrucción de tono): ChatJPT le
        pide al modelo leer palabra por palabra y te avisa si su lectura se
        aparta.
      Los textos largos se dividen automáticamente y se unen en un solo
      archivo MP3 o WAV.

[1.25.0] — 2026-11-03
  Añadido
    - ⏩ Extender debajo de cada video de Gemini Omni y Grok: describe lo que
      pasa después (opcional). Omni agrega unos 10 s por turno, hasta 40 s
      en total, manteniendo personajes, movimiento y sonido coherentes; Grok
      agrega de 2 a 10 s (video de origen de 15 s como máximo: un video de
      Grok de 10 s se extiende una vez). El botón se desactiva al llegar al
      límite.
    - ✏️ Editar el video (Gemini Omni): cambia un elemento con una
      instrucción (ej. "haz invisible el violín"), el resto se conserva;
      ediciones y extensiones se encadenan.

[1.24.0] — 2026-11-03
  Añadido
    - Nuevo modo 🎙️ Voz (MiniMax): escribes un texto y obtienes un archivo de
      audio en la conversación (reproductor + descarga, conservado al
      recargar). Speech 2.8 HD o Turbo, todas las voces de MiniMax agrupadas
      por idioma, emoción, velocidad, tono, volumen, idioma, efecto de
      sonido, MP3 / WAV / FLAC. Sonidos como (laughs) y pausas <#1.5#> se
      escriben en el texto. Los textos largos se dividen automáticamente y se
      unen en un solo archivo MP3.
    - Tus propias voces: crear una a partir de una descripción (3 $) o
      clonar una a partir de una grabación de 10 s a 5 min (1,50 $, casilla
      de consentimiento obligatoria); listarlas y eliminarlas.

[1.23.0] — 2026-11-03
  Añadido
    - Nuevo proveedor: MiniMax (grupo China, plataforma internacional).
      • Chat: MiniMax M3.1 Flash (siempre razona; elige el esfuerzo, de
        Bajo a Máximo) y MiniMax M3 (razonamiento 🧠 opcional); contexto
        de un millón de tokens, lee imágenes adjuntas, búsqueda web 🌐
        (0,01 $ por búsqueda; MiniMax no lista sus fuentes).
      • Imágenes: Image-01 (0,0035 $ por imagen), 8 formatos, hasta 9
        imágenes a la vez, semilla, optimización automática de la
        instrucción; una foto de persona adjunta sirve de referencia (se
        conserva el rostro).
      • Video: Hailuo 2.3 (768P 6 o 10 s, o 1080P 6 s), Hailuo 2.3 Fast
        (a partir de una imagen) y Hailuo 02; una imagen adjunta se vuelve
        el primer cuadro. Los modelos H3, más recientes, todavía no se
        pueden llamar desde un navegador (MiniMax bloquea la solicitud).

[1.22.0] — 2026-11-03
  Añadido
    - Nuevo proveedor: Bria (solo imágenes, entrenado con imágenes con
      licencia), en un nuevo grupo de claves "Israel". Al elegirlo, ChatJPT
      pasa a la pestaña Imagen. Modelos: Fibo 2 (calidad; la instrucción
      se reformula primero con Google Gemini) y Fibo Lite (rápido, sin pasar
      por Google). Opciones: hasta 21 formatos, resolución de 1 o 4 MP, 4
      estilos de foto, semilla; una foto adjunta sirve como punto de
      partida.
    - Tres menús de Bria debajo de cada imagen, de cualquier proveedor (se
      requiere clave de Bria):
      • 🪄 Bria: quitar el fondo (o decir qué conservar), reemplazarlo o
        desenfocarlo, quitar el sujeto, borrar o rellenar una zona, quitar
        un objeto nombrándolo, agregar o reemplazar un objeto, reescribir el
        texto de la imagen, edición libre con Fibo, fusión.
      • 🎨 Bria Estilo: restaurar una foto antigua, colorear, cambiar el
        estilo (13 estilos o el tuyo), la iluminación o la estación, boceto
        → imagen, mejorar, resolución ×2 / ×4, ampliar el encuadre,
        recortar al sujeto.
      • 🛍️ Bria Producto: recorte de producto, packshot, sombra,
        escenificaciones (por texto o imagen de referencia), integrar un
        producto en una escena, producto en la mano, prueba virtual,
        vehículos (escenificación, efectos, armonización, reflejos,
        llantas) y adaptación de un anuncio terminado a hasta 10 formatos.
  Mejorado
    - Con Bria elegido, ✂️ Quitar el fondo, ⬚ Formato y ✏️ Editar usan Bria.

[1.21.0] — 2026-11-03
  Añadido
    - Nuevo proveedor: Recraft (solo imágenes), en un nuevo grupo de
      claves "Reino Unido". Al elegirlo, ChatJPT pasa a la pestaña Imagen
      (Chat, Vibe Coder y Código quedan en gris). 21 modelos con su
      precio: V4.1 (Flash, Pro, Utility para productos y maquetas), V4
      Styles, V4, V3 y V2, incluidos modelos vectoriales que producen
      imágenes SVG.
    - Opciones de Recraft en el panel Imagen: hasta 6 imágenes a la vez,
      estilos predefinidos (V2 / V3) y tus propios estilos creados a
      partir de 1 a 10 imágenes de referencia, paleta de colores y color
      de fondo, elementos a evitar, palabras ubicadas en lugares precisos
      (V3), foto adjunta como punto de partida (parecido ajustable),
      "Mejorar mi instrucción" y saldo de Recraft restante.
    - Ajustes finos: semilla (para obtener la misma imagen otra vez), nivel
      de creatividad y "sin texto" (V3), pesos de los colores, los 14
      formatos de Recraft y tamaños exactos en píxeles, e importación de un
      estilo existente por su identificador.
    - Menú 🖌️ Recraft debajo de cada imagen, de cualquier proveedor (se
      requiere clave de Recraft): quitar, reemplazar o generar el fondo,
      borrar o repintar una zona, remix, vectorizar a SVG, ampliar
      (nítido o creativo), mejorar los detalles (normal o sutil), ampliar el
      lienzo por lado o alejar, vectorizar para recorte (formas sin
      superposición). Los retoques siguen las variantes, el estilo y los
      elementos a evitar del panel, y también funcionan con imágenes SVG
      (resultado vectorial).
    - Las imágenes SVG se muestran de forma segura y se descargan en .svg.
  Mejorado
    - Con una clave de Recraft, ✂️ Quitar el fondo (transparencia real) y
      ⬚ Formato (extiende la imagen más allá de sus bordes, el original
      queda intacto) usan Recraft.
  Corregido
    - Los menús debajo de una imagen (Formato, Animar, Recraft) se
      cortaban cuando la imagen estaba arriba en la conversación: ahora se
      abren hacia abajo si no hay espacio arriba.
    - Los nombres de los modelos de imagen vuelven a traducirse al cambiar
      de idioma.
    - En móvil, las listas del panel Imagen ya no se salen de la pantalla.

[1.20.0] — 2026-11-03
  Añadido
    - Nuevo proveedor: Upstage (Solar), en un nuevo grupo de claves
      "Corea del Sur" (debajo de Francia). Modelos: Solar Pro 4 (insignia,
      contexto 512k) y Solar Mini 4 (rápido, muy económico). Solo texto;
      idiomas oficiales: inglés, coreano y japonés. El razonamiento 🧠 se
      puede activar o desactivar.
  Mejorado
    - Adjuntar una imagen con un modelo que no lee imágenes (DeepSeek,
      Upstage, algunos modelos de Qwen, Cohere y Mistral…) ahora muestra
      un aviso, y la imagen ya no se envía a ese modelo (la solicitud
      fallaba). Se le indica al modelo que había una imagen adjunta; la
      imagen se queda en la conversación para los modelos que la leen,
      también en la comparación.
    - Las imágenes BMP y AVIF se convierten a JPEG al adjuntarlas.
  Corregido
    - Las imágenes en otros formatos (HEIC, TIFF…) y los archivos
      binarios se leían como texto: se enviaban megabytes de caracteres
      ilegibles al modelo (error "conversación demasiado larga"). Ahora se
      rechazan, con un mensaje que dice qué hacer.
    - Un archivo ilegible conserva su mensaje de error, en lugar de ser
      reemplazado por "N archivo(s) listo(s)".

[1.19.0] — 2026-11-03
  Añadido
    - Nuevo proveedor: Meta (Muse), en el grupo de claves "Estados
      Unidos". Modelos: Muse Spark 1.3 (último, recomendado), Muse Wonder
      (vista previa, el más potente) y Muse Spark 1.3 Contributor (mucho
      más barato, pero Meta usa tus conversaciones para entrenar sus
      modelos — indicado en su nombre). El razonamiento siempre está
      activo: elige el esfuerzo, de Mínimo a Máximo; se muestra un resumen
      del razonamiento. Búsqueda web 🌐 con fuentes, imágenes y PDF
      adjuntos. Meta no conserva la conversación.
    - Nuevos modelos de OpenAI: GPT-6.1 Terra, GPT-6 Sol, GPT-5.6 Sol,
      GPT-5.6 Terra, GPT-5.6 Luna y Chat Latest (el modelo Instant de
      ChatGPT). Los modelos GPT-6 y GPT-5.6 muestran un resumen de su
      razonamiento.
  Mejorado
    - Los archivos de Word (.docx) y Excel (.xlsx) ahora se leen de
      verdad: el texto, las tablas y las hojas de cálculo (fechas
      incluidas) se envían al modelo, en lugar del contenido ilegible del
      archivo.
    - El grupo de claves Estados Unidos reparte sus 6 claves en columnas
      iguales.
  Corregido
    - Regenerar 🔄 ahora reenvía también las imágenes adjuntas: una
      pregunta sobre una foto se regeneraba sin la foto.
    - Con el razonamiento desactivado, GPT-6 Luna (y los nuevos modelos
      GPT-6 / 5.6) lo desactivan de verdad; GPT-6 Astra y 6.1 Sol se
      quedan en su nivel más ligero.
    - Una respuesta cortada por falta de espacio muestra el botón
      "Continuar", y una falla a mitad de una respuesta muestra su error
      (OpenAI, Grok y Meta con razonamiento o búsqueda web).
  Eliminado
    - o4-mini, GPT-4.1 nano y GPT Image 1, retirados por OpenAI el 23 de
      octubre de 2026.

[1.18.0] — 2026-11-02
  Añadido
    - Nuevo proveedor: Cohere (Toronto), en el grupo de claves "Canadá".
      Modelos: Command A+ (último, razonamiento, imágenes), Command A
      Reasoning, Command A Vision (imágenes, documentos), Command A
      (contexto de 256k), North Mini Code (código), Command R7B (rápido,
      económico) y Command A Translate (traducción). El razonamiento se
      activa o desactiva en Command A+ y Command A Reasoning. Hay una
      clave de prueba gratuita.
  Mejorado
    - Los errores de Alibaba ahora indican la región usada (Internacional
      o China continental), para detectar una clave ingresada en la
      región equivocada.

[1.17.0] — 2026-10-25
  Añadido
    - Gemma 4, los modelos de código abierto de Google, en la lista de
      Gemini: Gemma 4 31B y Gemma 4 26B A4B (más rápido). Misma clave que
      Gemini. El razonamiento se activa o desactiva; funcionan las
      imágenes, las instrucciones de sistema y la búsqueda web 🌐. La
      lectura de enlaces 🔗 se oculta para Gemma (Google no la admite
      para estos modelos).

[1.16.0] — 2026-10-25
  Añadido
    - Nuevo proveedor: Augure (Montreal), en un nuevo grupo de claves
      "Canadá". Modelos: Ossington 5 (último, razonamiento), Rosedale One
      (premium, contexto de 1M), Tofino 3 (rápido, económico) y Ossington
      4.1 (derecho canadiense, francés de Quebec). Alojado en Canadá o con
      socios europeos, nunca en Estados Unidos. El razonamiento se activa
      o desactiva (salvo Tofino 3, que no razona); se aceptan imágenes
      adjuntas. Como exigen las condiciones de Augure, "Powered by Augure"
      aparece junto a cada respuesta de Augure.
  Corregido
    - El bloque de razonamiento 🧠 ya no aparece vacío ("~0 tokens") cuando
      un modelo no envía texto de razonamiento.
    - Algunos modelos respondían en español a una pregunta en francés: la
      instrucción de idioma ya no usa el español como ejemplo.
    - Un error que ocurre a mitad de una respuesta ahora se muestra en
      lugar de ignorarse en silencio.

[1.15.0] — 2026-10-25
  Añadido
    - Nuevo proveedor: Kimi de Moonshot AI (grupo China). Modelos: Kimi
      K3.1 Pro, Kimi K3.1 Pro Highspeed (más rápido) y Kimi K3, todos con
      entrada de imágenes. Siempre razonan: elige el esfuerzo (Bajo, Alto,
      Máximo) junto al modelo; el razonamiento aparece en el bloque 🧠 y se
      reenvía a Kimi en los turnos siguientes, como recomienda Moonshot.
      Kimi también funciona en modo comparación. Plataforma internacional
      (platform.kimi.ai).

[1.14.0] — 2026-10-25
  Añadido
    - Nuevo proveedor: Mistral AI (Francia). Modelos: Mistral Large 4
      (vista previa, plan de pago), Mistral Medium 3.5 (agentes, código),
      Mistral Small 4 (rápido, económico) y Codestral (código). El
      razonamiento se activa o desactiva; aparece en el bloque 🧠
      habitual. Se pueden adjuntar imágenes a Large 4 y Medium 3.5.
      Mistral también funciona en modo comparación y para la
      transcripción de PDF escaneados.
  Cambiado / Mejorado
    - Las claves API se agrupan por país: Estados Unidos, Francia y
      China. La lista de proveedores usa los mismos grupos.
    - Los mensajes de error también muestran, entre paréntesis, el mensaje
      exacto del proveedor (por ejemplo, un límite de solicitudes frente a
      un modelo no incluido en tu plan), para entender mejor el problema.

[1.13.0] — 2026-10-23
  Añadido
    - El editor de imágenes ahora funciona con Gemini (Nano Banana), Qwen
      Image y Grok Imagine, no solo con OpenAI. La edición usa el proveedor
      seleccionado si edita imágenes; si no, OpenAI (u otro proveedor con
      clave). El editor de dibujo indica qué modelo se usará.
      - Gemini, Qwen y Grok no tienen máscara ni fondo transparente:
        🧽 Borrar envía la zona pintada de rojo, y ✂️ Quitar el fondo pide un
        fondo verde liso que luego se quita en tu navegador (bordes algo
        menos precisos que con OpenAI).
      - En modo Imagen, una foto adjunta se edita con los cuatro
        proveedores.
    - Tres formatos nuevos en ⬚ Formato, como en Grok: Foto 3:2, Cine 21:9 y
      Banner 5:2 (Banner se oculta para Gemini, que no lo admite). Las
      ediciones con Grok usan la resolución elegida en el panel Imagen.
    - Alibaba: un segundo campo de clave para la región China continental,
      debajo del de la región Internacional. El menú "Región" elige a la
      vez la clave y el servidor; si solo hay una clave, la región la sigue,
      y aparece un aviso si la región elegida no tiene clave.
    - 🎬 Animar (Grok), debajo de cada imagen: la convierte en un video de
      10 segundos cuyo primer cuadro es tu imagen, con Grok Imagine Video —
      siempre Grok, sea cual sea el proveedor seleccionado, así que se
      requiere una clave de xAI (el botón y su menú lo indican). Tres
      opciones, como en Grok:
      - ✏️ Con una indicación: describe el movimiento en tu próximo mensaje.
      - ⚡ Animación rápida: Grok anima la imagen por sí solo.
      - 🔁 Bucle: tu imagen se fija de nuevo justo antes del final, así el
        video termina donde empieza y se repite sin cortes (también se
        reproduce en bucle en el reproductor).
  Corregido
    - Grok: las herramientas de dibujo fallaban con una imagen recién
      generada ("la imagen quizá ya no esté disponible"). Las imágenes de
      Grok ahora se reciben directamente en lugar de por un enlace temporal,
      lo que además las conserva en la conversación.
    - Qwen (región Internacional): su almacenamiento de imágenes no deja que
      el navegador lea los píxeles. Las herramientas que los necesitan
      aparecen en gris con una explicación en lugar de fallar; Editar y
      Formato siguen funcionando.
    - Las ediciones con Qwen conservan las proporciones de la imagen de
      origen, y Comentar ya no deja el marcador numerado en el resultado.

[1.12.0] — 2026-10-23
  Añadido
    - Editor de imágenes, herramientas de dibujo (OpenAI GPT Image). Tres
      botones nuevos debajo de cada imagen abren un editor a pantalla
      completa, con una ayuda emergente en cada control:
      - 🧽 Borrar: pinta sobre lo que debe desaparecer (en rojo translúcido)
        y, si quieres, di qué poner en su lugar. Se envía una máscara precisa
        de la zona pintada: solo esa zona cambia.
      - 🖍️ Anotar: dibuja sobre la imagen (6 colores, pincel ajustable) y, si
        hace falta, explica tus dibujos. El modelo aplica los cambios y quita
        las anotaciones.
      - 💬 Comentar: haz clic para fijar notas numeradas en puntos precisos y
        escribe un pedido para cada una. Cada pedido se aplica en su lugar.
    - Cada editor tiene Deshacer, Borrar todo, Cancelar (o Esc) y Aplicar
      (activo en cuanto hay algo que aplicar). El resultado es una nueva
      imagen en la conversación, que también se puede editar; un fondo
      quitado sigue transparente.

[1.11.0] — 2026-10-23
  Añadido
    - Editor de imágenes (OpenAI GPT Image 2.5), en una barra de herramientas
      debajo de cada imagen — sin importar qué proveedor la creó — con una
      ayuda emergente en cada opción:
      - ✏️ Editar: la imagen aparece sobre el cuadro de texto; tu próximo
        mensaje describe el cambio (p. ej. "agrega un sombrero"). El resultado
        es una nueva imagen que también se puede editar: los cambios se
        encadenan.
      - ✂️ Quitar el fondo: recorta el sujeto sobre un fondo transparente
        (PNG). La transparencia se conserva en las ediciones siguientes.
      - ⬚ Formato: Cuadrado 1:1, Vertical 3:4, Historia 9:16, Horizontal
        4:3, Panorámico 16:9 — el modelo completa los bordes sin deformar el
        sujeto.
      - 💾 Descargar.
    - En el modo Imagen con OpenAI, una foto adjunta ahora se edita según tu
      mensaje (antes se ignoraba).
    - Las imágenes transparentes se muestran sobre un tablero de cuadros: un
      fondo quitado se ve claramente.
  Cambiado / Mejorado
    - La leyenda de las imágenes y el botón Descargar ahora están traducidos
      (solo existían en inglés / francés).

[1.10.1] — 2026-10-18
  Añadido
    - Gemini 4 Argon (gemini-4-argon), el nuevo modelo insignia de
      razonamiento de Google (contexto de 1M tokens), ahora primero en la
      lista de Gemini. Niveles de razonamiento: Bajo, Medio, Alto. Su límite
      de salida sube a 32 000 tokens (64 000 en los modos Código y Vibe
      Coder), porque su razonamiento cuenta dentro de ese límite. La búsqueda
      web, la lectura de enlaces, el modo Comparación y la transcripción de
      PDF escaneados funcionan con él.

[1.10.0] — 2026-10-17
  Añadido
    - Ahora se pueden leer los PDF escaneados (páginas compuestas de imágenes,
      sin texto). Al adjuntar uno, una ventana ofrece dos opciones, con el
      costo mostrado de antemano:
      - Transcribir a texto (OCR): el modelo seleccionado lee cada página una
        sola vez y extrae su texto. Sin límite de páginas (se procesan de tres
        en tres), una barra de progreso con los tokens ya usados, un botón
        Detener (las páginas ya hechas se conservan) y el costo real al final.
        Luego el texto se adjunta como un PDF normal: las preguntas siguientes
        cuestan poco.
      - Adjuntar las páginas como imágenes: el modelo "ve" las páginas (mejor
        para diagramas), pero se reenvían con cada pregunta (costo más alto),
        y algunos proveedores rechazan más de unas 100 páginas.
    - Se detectan los modelos que no leen imágenes (DeepSeek, GLM, Qwen
      Coder…) y la ventana explica por qué. Con Perplexity solo se ofrece la
      opción de imágenes (cada solicitud de transcripción lanzaría búsquedas
      web).

[1.9.2] — 2026-10-17
  Seguridad
    - PDF.js (que lee el texto de los PDF adjuntos) pasa de la 3.11.174, que ya
      no recibe mantenimiento, a la 6.4.299. La nueva versión ya no usa eval,
      lo que elimina de raíz el problema CVE-2024-4367.
    - La biblioteca PDF.js y su worker (procesamiento en segundo plano) ahora
      se verifican mediante su huella SHA-512 (contrastada en dos CDN); un
      archivo modificado se rechaza. La versión anterior no verificaba el
      worker.
  Cambiado / Mejorado
    - Extracción del texto de los PDF más rápida (unas 3 veces en un documento
      de 14 páginas).
  Nota
    - Los PDF escaneados (páginas compuestas de imágenes) siguen sin texto
      extraíble: se avisa al modelo de que el PDF está escaneado, como antes.

[1.9.1] — 2026-10-17
  Seguridad
    - DOMPurify (que limpia las respuestas de las IA antes de mostrarlas) pasa
      de la 3.0.9 a la 3.4.17, lo que corrige omisiones conocidas (p. ej.
      CVE-2024-45801), con una nueva huella de integridad SRI.
    - Importación de PDF: PDF.js ahora funciona con isEvalSupported
      desactivado, la mitigación oficial de CVE-2024-4367 (ejecución de
      JavaScript mediante una fuente de PDF manipulada).
    - Vista previa HTML "Abrir en una pestaña": la página generada ahora se
      abre dentro de un marco aislado (sandbox), como la vista previa del
      chat; ya no puede acceder al almacenamiento de ChatJPT (claves API).
    - Guía de claves API: consejo de usar una clave distinta con un límite de
      gasto mensual, y de usar ChatJPT en una computadora de confianza.
  Eliminado
    - Veo 3.1, Veo 3.1 Lite y Veo 3.1 Fast (Google los retira el 2026-10-22).
      El video de Gemini ahora usa Gemini Omni 1.1 Flash.

[1.9.0] — 2026-10-17
  Añadido
    - Nuevo proveedor: Perplexity (Agent API). Las respuestas siempre buscan en
      la web y citan sus fuentes. Cinco niveles, del más rápido al más
      profundo: Búsqueda rápida (Fast), Búsqueda (Estándar), Investigación
      multifuente (Medium), Investigación profunda (High, varios minutos) y
      Agente de investigación avanzado (X-High, muy lento y costoso).
    - El bloque 🧠 muestra la investigación en vivo: los razonamientos del
      modelo, las búsquedas que hace (🔎) y las páginas que abre (🌐).
    - Los marcadores de cita en la respuesta se convierten en pequeños enlaces
      clicables (¹ ²) hacia la fuente correspondiente, y las fuentes se
      listan debajo de la respuesta.
    - Funciona en el modo Comparación. La guía de claves API tiene una nueva
      sección Perplexity.

[1.8.2] — 2026-10-17
  Añadido
    - Modelos GLM de Z.ai: GLM-5.3 (razonamiento siempre activo, mostrado en el
      bloque 🧠), GLM-5.2 y GLM-5.1 (casilla de razonamiento). Los sirve Alibaba
      Cloud Model Studio, con la misma clave API que Qwen. La API propia de Z.ai
      no se puede usar desde un navegador (bloquea las solicitudes del
      navegador, CORS): usar Alibaba es la forma de usar GLM en ChatJPT.
  Cambiado / Mejorado
    - El proveedor "Qwen (Alibaba)" pasa a llamarse "Alibaba (Qwen, GLM)". Tu
      clave y tus ajustes guardados se conservan.

[1.8.1] — 2026-10-16
  Añadido
    - Qwen: Qwen3.7 Max, Qwen3.7 Flash (muy económico), Qwen Flash y Qwen3 Coder
      Flash. El modo de razonamiento está disponible en Qwen3.7 Max, Qwen3.7
      Flash y Qwen Flash.
    - Imágenes Qwen: Qwen Image 3.0 (más rápido y más barato que 3.0 Pro), Qwen
      Image 2.1 Pro y Qwen Image 2.1 Turbo (económico).
  Eliminado
    - Modelos Qwen que ya no figuran en el catálogo actual de Qwen: Qwen Turbo
      (reemplazado por Qwen Flash), Qwen3 Max, Qwen3 Coder Plus (reemplazado por
      Qwen3 Coder Flash) y Qwen Image Max.

[1.8.0] — 2026-10-06
  Añadido
    - Claude: Fable 5.1 (el más reciente), Opus 5.5, Sonnet 5.5, Opus 5 y
      Sonnet 5. En los modelos con adaptive thinking siempre activo, un resumen
      legible del razonamiento se muestra en el bloque 🧠, y un selector de
      esfuerzo (bajo → máximo) reemplaza el antiguo presupuesto de tokens.
    - OpenAI: GPT-6 Astra (el más reciente), GPT-6.1 Sol y GPT-6 Luna, a través
      de la API Responses para mostrar un resumen de su razonamiento. Imágenes:
      GPT Image 2.5 Sunburst (calidad) y Flare (rápido).
    - Gemini: 3.8 Flash (el más reciente), 3.7 Flash, 3.6 Flash y 3.5 Flash Lite.
      Imágenes: Nano Banana 2.1 (el más reciente) y Nano Banana 2 Lite. Video:
      Gemini Omni 1.1 Flash (con audio generado), mediante la nueva Interactions
      API.
    - Grok: 4.7 (el más reciente), 4.6 y 4.5, con razonamiento visible (mediante
      la API Responses de xAI) y selector de esfuerzo. Imágenes: Grok Imagine
      2.0. Video: Grok Imagine Video 1.5 y 1.5 Lite.
    - DeepSeek: V4 Pro y Flash, con una verdadera casilla de razonamiento
      (activado / desactivado) y una profundidad ajustable (reasoning effort).
    - Qwen: Qwen3.8 Max (el más reciente), Qwen3.7 Plus y Qwen3.8 Flash. El modo
      de razonamiento ahora funciona con Qwen (mostrado en el bloque 🧠, con un
      presupuesto de razonamiento). Imágenes: Qwen Image 3.0 Pro.
    - Se muestra un mensaje claro cuando Claude rechaza una solicitud (filtro de
      seguridad), en lugar de una respuesta vacía.
  Cambiado / Mejorado
    - Límite de salida más alto para los modelos cuyo razonamiento cuenta dentro
      de ese límite (Claude adaptativo, GPT-6, Grok 4.5+, DeepSeek con
      razonamiento): las respuestas largas ya no se cortan.
    - Gemini 3.8 / 3.7 Flash: el nivel de razonamiento "Mínimo", rechazado por
      estos modelos, se oculta.
    - Gemini Nano Banana 2 y Nano Banana Pro usan ahora sus identificadores
      estables.
    - Los modelos Veo 3.1 indican su fecha de fin (Google los retira el
      2026-10-22; Gemini Omni los reemplaza).
  Eliminado
    - Modelos retirados (o a punto de serlo) por sus proveedores: DeepSeek V3 / R1
      (deepseek-chat, deepseek-reasoner), Claude Opus 4.1, o3-pro, GPT Image 1.5
      y 1 Mini, Imagen 4, Veo 2.0 y las previews de imágenes de Gemini.
    - Video de OpenAI (Sora 2): OpenAI retiró Sora 2 y su API Videos el
      2026-09-24, sin reemplazo. La pestaña Video ahora está desactivada para
      OpenAI.
  Corregido
    - El botón "Mostrar" del bloque de razonamiento nunca mostraba el
      razonamiento (para todos los proveedores). Ahora se despliega y se pliega
      correctamente.

[1.7.1] — 2026-06-09
  Añadido
    - Claude Fable 5 (claude-fable-5), el modelo más capaz de Anthropic en
      disponibilidad general (contexto de 1M tokens), añadido a la lista de modelos
      Claude y mostrado como el más reciente. Usa adaptive thinking siempre activo
      (sin casilla de razonamiento configurable). La búsqueda web y la lectura de
      enlaces funcionan como con los demás modelos Claude.

[1.7.0] — 2026-06-08
  Añadido
    - Leer enlaces pegados (casilla opcional 🔗, desactivada por defecto, distinta
      de la búsqueda web): el modelo abre y lee el contenido real de la(s) URL que
      pegas en tu mensaje, en lugar de adivinar a partir de la dirección. La página
      leída se muestra como fuente en la que se puede hacer clic. La obtención se
      realiza en el servidor del proveedor (sin CORS), por lo que funciona
      directamente desde el navegador. Un aviso indica que consume más tokens (lee
      toda la página). Disponible para Gemini (herramienta url_context), Claude
      (herramienta web_fetch), OpenAI y Grok (herramienta web_search, que también
      abre una URL específica). No disponible para DeepSeek/Qwen (sin herramienta
      de lectura). También disponible en el modo comparación.
  Cambiado / Mejorado
    - Lectura de enlaces fiable para OpenAI y Grok: estas API no tienen una
      primitiva dedicada de lectura de URL (solo web_search, que «decide» si abre
      una página o no — antes intermitente). Al leer un enlace (sin búsqueda web
      amplia), la búsqueda ahora se restringe al/los dominio(s) de la URL pegada
      mediante allowed_domains, forzando al modelo a abrir esa página.

[1.6.2] — 2026-06-07
  Cambiado / Mejorado
    - Las etiquetas de tipos de gráficos ahora están completamente localizadas
      (FR/EN/ES): el badge visible y el nombre accesible (aria-label) muestran el
      nombre traducido del tipo (p. ej. « Gráfico de barras » / « Bar Chart » /
      « Graphique à barres »).

[1.6.1] — 2026-06-07
  Añadido
    - Español (latinoamericano) agregado como tercer idioma de la interfaz. El
      botón de idioma ahora alterna FR → EN → ES y muestra el idioma actual.
      Todas las cadenas de la interfaz, las etiquetas de modelos y los ejemplos
      de Vibe Coder están traducidos; el README, la guía de claves API, la
      LICENSE y este changelog incluyen una sección en español.

[1.6.0] — 2026-06-07
  Añadido
    - Contador de tokens: cada respuesta muestra su consumo exacto (↑ entrada /
      ↓ salida, según lo reportado por la API), más un total por conversación en
      la barra inferior. Solo tokens (sin estimación de precio). Ayuda a ver lo
      que cuesta realmente cada intercambio.
    - Búsqueda web + Fuentes (interruptor opcional 🌐, desactivado por defecto):
      el modelo busca en la web en tiempo real y la respuesta va seguida de una
      lista "Fuentes" plegable (línea completamente clicable, etiqueta legible o
      dominio). Disponible para Gemini (grounding de Google Search), Grok (xAI
      Agent Tools / API Responses), Claude (herramienta web_search) y OpenAI
      (web_search vía API Responses). Un aviso advierte que consume más tokens
      (+ costos de búsqueda). Las fuentes persisten tras recargar. El interruptor
      ("🌐 Búsqueda web + fuentes") también está disponible en el modo
      Comparación (cada modelo comparado lo usa solo si su proveedor lo soporta).
      No disponible para DeepSeek (sin búsqueda nativa) ni Qwen (DashScope no
      expone las fuentes en modo compatible con OpenAI).
  Corregido
    - Modo comparación: borrar el chat (o cambiar/crear una conversación)
      mientras una elección de comparación seguía pendiente ya no bloquea el
      envío — el estado pendiente se reinicia y los flujos en curso se cancelan
      (antes había que recargar la página).
    - Los gráficos solo se producen cuando se solicita explícitamente una
      visualización: antes, un modelo débil podía devolver un gráfico en lugar
      de una respuesta en texto (se añadió una salvaguarda al prompt).

[1.5.1] — 2026-06-07
  Añadido
    - Editar una respuesta de la IA (✎): reemplaza su texto en el lugar; se
      vuelve a renderizar (código, tablas, gráficos), sin regeneración ni
      truncamiento. El texto corregido se vuelve el contexto para el resto de la
      conversación. (Enter = nueva línea; Ctrl/Cmd+Enter = guardar.)

[1.5.0] — 2026-06-06
  Añadido
    - Persistencia de imágenes (IndexedDB): las imágenes generadas ahora
      sobreviven a las recargas y a los cambios de conversación. Los turnos del
      modo imagen se registran en la conversación (visibles en la lista, la
      búsqueda y la exportación). Almacenadas localmente fuera de la cuota de
      localStorage; la descarga (💾) sigue siendo la copia duradera.
    - El pulgar 👎 ahora actúa sobre la IA: una nota pasiva le indica al modelo
      que la respuesta no satisfizo (se corrige en el siguiente turno), y una
      caja "↻ Mejorar" (con un motivo opcional) regenera una mejor respuesta.
    - El pulgar 👍 le indica al modelo que mantenga ese enfoque.
    - Enlace "reportar un error" en la caja del 👎, con una confirmación para
      distinguir un error de la app de una respuesta simplemente insatisfactoria.

[1.4.1] — 2026-06-06
  Añadido
    - Botón "volver abajo": aparece cuando subes a releer durante el streaming;
      un clic regresa al último mensaje.
    - Renombrar una conversación: doble clic en su título en el panel (Enter
      para confirmar, Esc para cancelar, vacío restaura el título automático).
  Cambiado / Mejorado
    - Refactorización interna: las cinco funciones de streaming comparten un
      núcleo común postStream(), y los límites de tokens de salida están
      centralizados (TOKEN_LIMITS). Sin cambio de comportamiento.

[1.4.0] — 2026-06-06
  Añadido
    - Conversaciones múltiples: un panel lateral (☰) para crear, cambiar,
      eliminar y exportar todo. Almacenamiento clave-por-conversación con
      migración automática de la conversación única anterior. Las más antiguas
      nunca se borran en silencio: la generación se bloquea con un mensaje claro
      (eliminar/exportar) antes de llegar al límite del navegador.
    - Búsqueda en la conversación (🔍): resalta las coincidencias con navegación
      anterior/siguiente; sin distinción de mayúsculas ni acentos.
    - Editar un mensaje enviado (✎): la conversación se trunca desde ese punto y
      la IA responde al prompt corregido.
    - Regenerar una respuesta con otro modelo (🔀): mismo prompt, modelo
      diferente, para comparar rápidamente.
    - Atajo de teclado: Esc detiene la generación en curso.
  Cambiado / Mejorado
    - Streaming: autodesplazamiento "adherente" — subir a releer ya no pelea con
      el desplazamiento; el resaltado de sintaxis se difiere al render final
      (streaming mucho más fluido en bloques de código grandes).
    - Los gráficos se reducen para caber en pantallas pequeñas (sin
      desbordamiento); cada lienzo tiene un nombre accesible (role=img +
      aria-label).

[1.3.0] — 2026-06-05
  Añadido
    - Proveedor Grok (xAI) — ubicado entre Gemini y DeepSeek (modelos
      estadounidenses agrupados):
        - Chat: grok-4.3 (insignia), grok-4.20 (razonamiento / sin
          razonamiento), grok-build-0.1. Streaming compatible con OpenAI.
        - Imagen: grok-imagine-image-quality (síncrono), con selectores de
          formato y resolución.
        - Video: grok-imagine-video (Grok Imagine) — 10 s, 720p, audio nativo
          (submit + polling, como Sora/Veo). 3.er proveedor de video tras
          Sora/Veo.
    - Botón "Borrar las claves" en el panel de claves: elimina todas las claves
      API almacenadas del navegador con un clic (con confirmación) — útil en una
      computadora compartida.
  Corregido
    - Los errores de xAI (devueltos como cadena, no como objeto) ahora muestran
      su mensaje real en lugar de un genérico "HTTP Error 400" — los rechazos de
      moderación de contenido ahora son claros (Grok chat, imagen, video).
  Cambiado
    - Se eliminó un script de compilación de terceros (MyNinja) cargado pero sin
      usar: ya no hay JS de terceros ni telemetría en la página donde se
      ingresan las claves API.
    - Archivo fuente renombrado de ChatJPT_1_2_0.html a ChatJPT_1_3_0.html.
    - Número de versión actualizado a 1.3.0 (encabezado y pie de página, FR/EN).

[1.2.0] — 2026-06-04
  Añadido
    - Proveedor DeepSeek (DeepSeek V3 chat, DeepSeek R1 razonamiento),
      streaming compatible con OpenAI.
    - Proveedor Qwen (Alibaba DashScope): chat (qwen-max/plus/turbo, qwen3-max,
      qwen3-coder-plus) y generación de imágenes, con una región DashScope a
      elegir (Internacional / China continental).
    - Panel de claves API plegable con indicadores de estado por proveedor
      (clave guardada / faltante), mostrando ahora el nombre de cada proveedor
      junto a su punto de color.
    - Modo Comparación: ejecuta el mismo prompt en dos modelos lado a lado
      (cualquier proveedor, agrupados por proveedor), con ambas respuestas
      transmitidas en paralelo. Conserva la que prefieras con un clic — o
      descarta ambas; solo la respuesta conservada entra en el historial.
      Disponible en los modos Chat y Código.
    - Modo Vibe Coder: un modo para principiantes (no programadores). Un mentor
      paciente que detecta tu idioma, hace una pregunta de aclaración a la vez,
      presenta un plan de acción en lenguaje simple y ESPERA tu aprobación antes
      de construir, luego te guía paso a paso — señalando los botones de
      vista previa/descarga de la app, proponiendo próximos pasos concretos y
      anticipando errores comunes.
    - Vista previa HTML en vivo: cualquier página HTML completa muestra un botón
      👁 que la renderiza al instante en un iframe aislado (solo allow-scripts,
      sin acceso same-origin — el código previsualizado no puede leer tus claves
      API almacenadas), con una opción "abrir en una pestaña". Disponible en
      todos los modos.
  Corregido
    - Las salidas grandes (páginas HTML completas en un solo archivo) ya no se
      truncan en Gemini ni en los proveedores compatibles con OpenAI (DeepSeek,
      Qwen): su presupuesto de tokens de salida se eleva para los modos con
      mucho código.
  Cambiado
    - Archivo fuente renombrado de ChatJPT_1_1_1.html a ChatJPT_1_2_0.html.
    - Número de versión actualizado a 1.2.0 (encabezado y pie de página, FR/EN).

[1.1.1] — 2026-06-01
  Añadido
    - Claude Opus 4.8 (claude-opus-4-8) — ahora el modelo Claude por defecto y
      más capaz.
    - Selector de calidad de imagen para OpenAI (Baja/Media/Alta/Auto). La
      calidad estaba fijada en "Alta" (lo más lento); ahora es "Media" por
      defecto para una generación más rápida y es ajustable por el usuario.
    - Selector de tamaño de imagen para OpenAI (Cuadrado/Horizontal/Vertical/
      Auto), reemplazando el 1024×1024 fijo. Calidad y tamaño se guardan y se
      muestran solo para OpenAI.
    - Selectores de formato (relación) y resolución (1K/2K/4K) para las imágenes
      de Gemini, aplicados a Nano Banana e Imagen 4. Guardados y mostrados solo
      para Gemini. (Gemini no tiene una perilla de "calidad" Baja/Media/Alta; la
      resolución es su equivalente.)
    - Calificación pulgar arriba/abajo por respuesta de la IA, guardada con la
      conversación y restaurada al recargar.
    - Un banner "invítame un café" descartable, mostrado a lo sumo una vez por
      sesión y solo después de un 👍 (nunca después de un 👎).
    - Exportación de solo las respuestas calificadas con 👍 (cada una precedida
      de su pregunta), además de la exportación completa de la conversación.
  Corregido
    - Generación de video OpenAI (Sora): el menú Duración ahora ofrece los
      valores que la API de Sora realmente acepta (8/12/16/20 s) en lugar de los
      valores de Gemini Veo (8/6/4 s), que eran rechazados.
    - El polling de video ya no se queda bloqueado 20 minutos en silencio ante
      un error de la API; el error real se muestra tras algunos intentos
      fallidos.
    - Sora 2 Pro recibe un tiempo de espera más largo (~40 min), ya que los
      renders Pro son mucho más lentos que el modelo rápido; el mensaje de
      progreso ya no promete un irreal "1-3 min".
    - Los errores de video ahora también muestran el mensaje exacto del
      proveedor (y lo registran en la consola), para que los rechazos de
      moderación o de parámetros sean claros en lugar de quedar ocultos.
  Cambiado
    - Claude Opus 4.7 ya no está marcado como "Último" (pasó a legacy).
    - Archivo fuente renombrado de ChatJPT_1_1.html a ChatJPT_1_1_1.html.
    - Número de versión actualizado a 1.1.1 (encabezado y pie de página, FR/EN).

[1.1] — 2026
  Añadido
    - Primera versión pública.
    - Soporte multiproveedor: OpenAI, Anthropic (Claude), Google (Gemini).
    - Modos Chat, Código, Imagen y Video.
    - Modo Agente y Modo Razonamiento.
    - Tema claro / oscuro e interfaz bilingüe (FR/EN).
    - Almacenamiento local de claves API y preferencias (sin servidor).
    - Descarga de archivos (bloques de código, tablas CSV).

================================================================
