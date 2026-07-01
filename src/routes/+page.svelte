<script>
  import * as d3 from 'd3'

  // ─── 1. DATA ───────────────────────────────────────────
  const annualData = [
    { year: 1950, production: 2 }, { year: 1951, production: 2 }, { year: 1952, production: 2 },
    { year: 1953, production: 3 }, { year: 1954, production: 3 }, { year: 1955, production: 4 },
    { year: 1956, production: 5 }, { year: 1957, production: 5 }, { year: 1958, production: 6 },
    { year: 1959, production: 7 }, { year: 1960, production: 8 }, { year: 1961, production: 9 },
    { year: 1962, production: 11 }, { year: 1963, production: 13 }, { year: 1964, production: 15 },
    { year: 1965, production: 17 }, { year: 1966, production: 20 }, { year: 1967, production: 23 },
    { year: 1968, production: 27 }, { year: 1969, production: 32 }, { year: 1970, production: 35 },
    { year: 1971, production: 38 }, { year: 1972, production: 44 }, { year: 1973, production: 51 },
    { year: 1974, production: 52 }, { year: 1975, production: 46 }, { year: 1976, production: 54 },
    { year: 1977, production: 59 }, { year: 1978, production: 64 }, { year: 1979, production: 71 },
    { year: 1980, production: 70 }, { year: 1981, production: 72 }, { year: 1982, production: 73 },
    { year: 1983, production: 80 }, { year: 1984, production: 86 }, { year: 1985, production: 90 },
    { year: 1986, production: 96 }, { year: 1987, production: 104 }, { year: 1988, production: 110 },
    { year: 1989, production: 114 }, { year: 1990, production: 120 }, { year: 1991, production: 124 },
    { year: 1992, production: 132 }, { year: 1993, production: 137 }, { year: 1994, production: 151 },
    { year: 1995, production: 156 }, { year: 1996, production: 168 }, { year: 1997, production: 180 },
    { year: 1998, production: 188 }, { year: 1999, production: 202 }, { year: 2000, production: 213 },
    { year: 2001, production: 218 }, { year: 2002, production: 231 }, { year: 2003, production: 241 },
    { year: 2004, production: 256 }, { year: 2005, production: 263 }, { year: 2006, production: 280 },
    { year: 2007, production: 295 }, { year: 2008, production: 281 }, { year: 2009, production: 288 },
    { year: 2010, production: 313 }, { year: 2011, production: 325 }, { year: 2012, production: 338 },
    { year: 2013, production: 352 }, { year: 2014, production: 367 }, { year: 2015, production: 381 },
  ]

  // compute cumulative — running total of all production up to each year
  let runningTotal = 0
  const cumulativeData = annualData.map(d => {
    runningTotal += d.production
    return { year: d.year, production: runningTotal }
  })
  const totalEver = cumulativeData[cumulativeData.length - 1].production // 7,823 Mt

  // ─── 2. STATE (Svelte 5 runes) ────────────────────────
  let mode = $state('annual') // 'annual' or 'cumulative' — toggles what chart displays
  let tooltip = $state(null) // tooltip data on hover, null when not hovering
  let containerWidth = $state(680) // tracks wrapper width for responsive layout

  // ─── 3. DIMENSIONS ────────────────────────────────────
  const baseWidth = 680 // fixed viewBox width — SVG scales via width:100%
  const height = 480
  const marginTop = 120
  const marginRight = 20
  const marginBottom = 55
  const marginLeft = 75

  // ─── 4. DERIVED DATA — switches dataset when mode changes ──
  let data = $derived(mode === 'annual' ? annualData : cumulativeData)

  // ─── 5. SCALES — recalculate when data/mode changes ───
  let x = $derived(
    d3.scaleLinear()
      .domain(d3.extent(annualData, d => d.year)) // x domain stays same for both modes
      .range([marginLeft, baseWidth - marginRight])
  )

  let y = $derived(
    d3.scaleLinear()
      .domain([0, d3.max(data, d => d.production) * 1.1]) // y domain changes with mode
      .range([height - marginBottom, marginTop])
  )

  // ─── 6. GENERATORS — produce SVG path strings ─────────
  let areaGenerator = $derived(
    d3.area()
      .x(d => x(d.year))
      .y0(y(0)) // baseline at bottom
      .y1(d => y(d.production)) // top edge follows data
  )

  let lineGenerator = $derived(
    d3.line()
      .x(d => x(d.year))
      .y(d => y(d.production))
  )

  // ─── 7. PELLETS — hexagonal packed circles ─────────────
  // generate normalized positions once (0–1 range)
  // then scale to chart coords — stays stable across changes
  const pelletR = 2.5
  const gridSpacing = 0.014 // controls density — smaller = more pellets
  const rowHeight = gridSpacing * 0.866 // hex packing vertical offset
  const pelletGrid = []

  for (let ny = 0; ny < 1; ny += rowHeight) {
    const row = Math.floor(ny / rowHeight)
    const offset = row % 2 === 0 ? 0 : gridSpacing / 2 // offset every other row for hex pattern
    for (let nx = offset; nx < 1; nx += gridSpacing) {
      pelletGrid.push({
        nx: nx + (Math.random() - 0.5) * 0.003, // tiny jitter for organic feel
        ny: ny + (Math.random() - 0.5) * 0.003
      })
    }
  }

  // scale normalized positions to actual chart pixel coords
  let pellets = $derived(
    pelletGrid.map(p => ({
      cx: marginLeft + p.nx * (baseWidth - marginLeft - marginRight),
      cy: marginTop + p.ny * (height - marginTop - marginBottom)
    }))
  )

  // ─── 8. TICKS ─────────────────────────────────────────
  let yTicks = $derived(y.ticks(5))
  let topTick = $derived(yTicks[yTicks.length - 1])

  // ─── 9. LABELS — change with mode ─────────────────────
  let yAxisLabel = $derived(
    mode === 'annual' ? 'Annual production' : 'Cumulative production'
  )

  // ─── 10. TOOLTIP — find closest data point to mouse ───
  function handleMouseMove(event) {
    const svg = event.currentTarget
    const rect = svg.getBoundingClientRect()
    const mouseX = (event.clientX - rect.left) / rect.width * baseWidth // convert screen → SVG coords

    const yearAtMouse = x.invert(mouseX) // convert pixel → year
    const bisect = d3.bisector(d => d.year).left // binary search for closest point
    const i = Math.min(bisect(data, yearAtMouse, 1), data.length - 1)
    const d0 = data[i - 1]
    const d1 = data[i]
    const closest = (!d0 || (d1 && yearAtMouse - d0.year > d1.year - yearAtMouse)) ? d1 : d0

    tooltip = {
      x: x(closest.year), // crosshair x position
      y: y(closest.production), // dot y position
      year: closest.year,
      value: closest.production
    }
  }

  function handleMouseLeave() {
    tooltip = null // hide tooltip when mouse leaves chart
  }

  // ─── 11. DEBUG ────────────────────────────────────────
  $inspect(mode) // logs mode changes to console
</script>

<svelte:head>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Inter:wght@400&display=swap" rel="stylesheet" />
</svelte:head>

<!-- bind:clientWidth tracks container size for responsive -->
<div class="wrapper" bind:clientWidth={containerWidth}>

  <!-- headline changes with mode -->
  {#if mode === 'annual'}
    <h1>Global production of primary plastics have increased from <span class="black">2 to 381 million tonnes</span> in 65 years</h1>
  {:else}
    <h1>The world has produced a total of <span class="black">{(totalEver / 1000).toFixed(3)} billion tonnes</span> of plastic since 1950</h1>  {/if}

  <p class="subtitle">Global annual production of polymer resin and fibers, 1950–2015.</p>

  <!-- toggle between annual and cumulative -->
  <div class="toggle">
    <button
      class:active={mode === 'annual'}
      onclick={() => mode = 'annual'}
    >Annual</button>
    <button
      class:active={mode === 'cumulative'}
      onclick={() => mode = 'cumulative'}
    >Cumulative</button>
  </div>

  <svg
    viewBox="0 0 {baseWidth} {height}"
    style="width: 100%; height: auto;"
    onmousemove={handleMouseMove}
    onmouseleave={handleMouseLeave}
  >
    <!-- clipPath — pellets only show inside the area shape -->
    <defs>
      <clipPath id="area-clip">
        <path d={areaGenerator(data)} />
      </clipPath>
    </defs>

    <!-- gridlines — horizontal lines at each y tick -->
    {#each yTicks as tick}
      <line
        x1={marginLeft}
        x2={baseWidth - marginRight}
        y1={y(tick)}
        y2={y(tick)}
        stroke="#e8e7e1"
      />
    {/each}

    <!-- pellets — clipped to area shape, no fill just stroke -->
    <g clip-path="url(#area-clip)">
      {#each pellets as p}
        <circle
          cx={p.cx}
          cy={p.cy}
          r={pelletR}
          fill="none"
          stroke="#999"
          stroke-width="0.8"
        />
      {/each}
    </g>

    <!-- area outline — black line tracing top edge of data -->
    <path
      d={lineGenerator(data)}
      fill="none"
      stroke="#2c2c2a"
      stroke-width="1"
      class="data-line"
    />

    <!-- y-axis label — changes with mode -->
    <text
      x={marginLeft - 63}
      y={y(topTick) - 16}
      text-anchor="start"
      class="axis-label"
    >{yAxisLabel}</text>

    <!-- y-axis tick labels — Mt only on top tick -->
    {#each yTicks as tick}
      <text
        x={marginLeft - 8}
        y={y(tick)}
        text-anchor="end"
        dominant-baseline="middle"
        class="tick-label"
      >{tick.toLocaleString()}{tick === topTick ? ' Mt' : ''}</text>
    {/each}

    <!-- x-axis tick labels -->
    {#each x.ticks(8) as tick}
      <text
        x={x(tick)}
        y={height - marginBottom + 18}
        text-anchor="middle"
        class="tick-label"
      >{tick}</text>
    {/each}

    <!-- tooltip — vertical crosshair + dot + label -->
    {#if tooltip}
      <!-- vertical crosshair line -->
      <line
        x1={tooltip.x}
        x2={tooltip.x}
        y1={marginTop}
        y2={height - marginBottom}
        stroke="#2c2c2a"
        stroke-width="0.5"
        stroke-dasharray="4,3"
        class="crosshair"
      />
      <!-- dot on data point -->
      <circle
        cx={tooltip.x}
        cy={tooltip.y}
        r="4"
        fill="#2c2c2a"
        stroke="white"
        stroke-width="1.5"
        class="tooltip-dot"
      />
      <!-- background rect for readability -->
      <rect
        x={tooltip.x - 45}
        y={tooltip.y - 32}
        width="90"
        height="20"
        rx="3"
        fill="white"
        opacity="0.85"
      />
      <!-- text label showing year and value -->
      <text
        x={tooltip.x}
        y={tooltip.y - 18}
        text-anchor="middle"
        class="tooltip-text"
      >{tooltip.year}: {tooltip.value.toLocaleString()} Mt</text>
    {/if}

  </svg>

  <div class="footer">
    <span>Chart by: Dimuthu Attanayake</span>
    <span>Source: <a href="https://ourworldindata.org/grapher/global-plastics-production" target="_blank" rel="noopener">Geyer et al. (2017), Our World in Data</a></span>
  </div>
</div>

<style>
  /* ─── layout ─────────────────────────────────── */
  .wrapper {
    max-width: 680px;
    margin: 0 auto;
    padding: 2rem 2rem 2rem 7.4%;
    font-family: 'Inter', system-ui, sans-serif;
  }

  /* ─── headline ───────────────────────────────── */
  h1 {
    font-family: 'Playfair Display', Georgia, serif;
    font-size: 28px;
    font-weight: 700;
    color: #8a8983;
    margin: 0 0 6px 0;
    line-height: 1.2;
    transition: opacity 300ms ease; /* fade on mode switch */
  }

  .black {
    color: #2c2c2a;
  }

  .subtitle {
    font-family: 'Inter', system-ui, sans-serif;
    font-size: 13px;
    font-weight: 400;
    color: #999;
    margin: 0 0 12px 0;
  }

  /* ─── toggle buttons ─────────────────────────── */
  .toggle {
    display: flex;
    gap: 4px;
    margin-bottom: 12px;
  }

  .toggle button {
    font-family: 'Inter', system-ui, sans-serif;
    font-size: 12px;
    padding: 6px 14px;
    border: 1px solid #ddd;
    border-radius: 4px;
    background: #fff;
    color: #999;
    cursor: pointer;
    transition: all 200ms ease; /* smooth active state change */
  }

  .toggle button.active {
    background: #2c2c2a;
    color: #fff;
    border-color: #2c2c2a;
  }

  /* ─── axis labels ────────────────────────────── */
  .tick-label {
    font-family: 'Inter', system-ui, sans-serif;
    font-size: 12px;
    fill: #aaa;
  }

  .axis-label {
    font-family: 'Inter', system-ui, sans-serif;
    font-size: 12px;
    fill: #999;
  }

  /* ─── data line — CSS transition for mode switch ─ */
  .data-line {
    transition: d 600ms ease; /* animates path shape between annual ↔ cumulative */
  }

  /* ─── tooltip ────────────────────────────────── */
  .crosshair {
    pointer-events: none; /* so crosshair doesn't block mouse events */
  }

  .tooltip-dot {
    pointer-events: none;
    transition: cx 50ms, cy 50ms; /* smooth dot movement */
  }

  .tooltip-text {
    font-family: 'Inter', system-ui, sans-serif;
    font-size: 12px;
    font-weight: 600;
    fill: #2c2c2a;
    pointer-events: none;
  }

  /* ─── pellets — fade in on mode switch ────────── */
  circle {
    transition: opacity 400ms ease;
  }

  /* ─── clipPath — animates area shape change ───── */
  #area-clip path {
    transition: d 600ms ease; /* pellet boundary animates with area */
  }

  /* ─── footer ─────────────────────────────────── */
  .footer {
    display: flex;
    gap: 24px;
    margin-top: 2px;
    padding-left: 75px;
    font-family: 'Inter', system-ui, sans-serif;
    font-size: 10px;
    color: #aaa;
  }

  .footer a {
    color: #aaa;
    text-decoration: underline;
  }
</style>
