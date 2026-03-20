# Fortnite Case Clicker - Final Systems Check Output

## Updated File Tree
/.
  index.html
  styles.css
  /src
    data.js
    state.js
    save.js
    ui.js
    game.js
    audio.js
    upgrades.js
    integrity.js

## File: $file
```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Fortnite Case Clicker</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <div id="app">
    <section id="start-screen" class="screen">
      <div class="startscreen-art">
        <img
          class="startscreen-title"
          src="assets/startscreen/startscreen-fortnitetxt.png"
          alt="Fortnite Case Clicker"
        >
        <img
          class="startscreen-character"
          src="assets/startscreen/startscreen-blackknight.png"
          alt="Black Knight"
        >
      </div>

      <div class="startscreen-launcher">
        <div class="startscreen-actions">
          <button id="continue-btn" class="primary">Continue</button>
          <button id="new-game-btn">New Game</button>
          <button id="import-save-btn">Import Save</button>
          <button id="export-save-btn">Export Save</button>
          <button id="reset-save-btn" class="danger">Reset Save</button>
          <button id="start-settings-btn">Settings</button>
        </div>

        <aside class="start-info-panels">
          <section class="start-info-card">
            <h3>Save Status</h3>
            <div class="save-status-row"><span>Save found</span><strong id="save-status-found">No</strong></div>
            <div class="save-status-row"><span>Version</span><strong id="save-status-version">-</strong></div>
            <div class="save-status-row"><span>Last saved</span><strong id="save-status-last-saved">-</strong></div>
            <div class="save-status-row"><span>Last seen</span><strong id="save-status-last-seen">-</strong></div>
            <p id="save-status-message" class="card-message"></p>
          </section>

          <section id="offline-panel" class="start-info-card hidden">
            <h3>Offline Earnings</h3>
            <p id="offline-panel-text"></p>
            <div class="offline-actions">
              <button id="offline-collect-btn" class="primary">Collect</button>
              <button id="offline-dismiss-btn">Dismiss</button>
            </div>
          </section>
        </aside>
      </div>
    </section>

    <section id="game-screen" class="screen hidden">
      <header class="game-header">
        <img
          class="header-banner"
          src="assets/ui/shop-tab_ui-decoration.png"
          alt="Banner"
        >
        <div class="header-stats">
          <div class="stat-card">
            <span class="label">V-Bucks</span>
            <span id="header-vb" class="value">0</span>
          </div>
          <div class="stat-card">
            <span class="label">Chips</span>
            <span id="header-chips" class="value">0</span>
          </div>
          <div class="stat-card">
            <span class="label">Level</span>
            <span id="header-level" class="value">1</span>
          </div>
          <div class="stat-card">
            <span class="label">Prestige</span>
            <span id="header-prestige" class="value">0</span>
          </div>
        </div>
        <div class="xp-wrap">
          <div class="xp-text">
            <span id="header-xp-label">0 / 100 XP</span>
          </div>
          <div class="xp-bar">
            <div id="header-xp-fill" class="xp-fill"></div>
          </div>
        </div>
      </header>

      <nav class="tab-nav" aria-label="Game Tabs">
        <button class="tab-btn active" data-tab="earn">Earn</button>
        <button class="tab-btn" data-tab="shop">Shop</button>
        <button class="tab-btn" data-tab="inventory">Inventory</button>
        <button class="tab-btn" data-tab="casino">Casino</button>
        <button class="tab-btn" data-tab="upgrades">Upgrades</button>
        <button class="tab-btn" data-tab="achievements">Achievements</button>
        <button class="tab-btn" data-tab="settings">Settings</button>
      </nav>

      <main class="tab-panels">
        <section id="panel-earn" class="tab-panel active">
          <div class="panel-title-row">
            <h2>Earn</h2>
            <span
              class="help-tip"
              role="button"
              tabindex="0"
              aria-label="Earn help"
              title="Earn uses click VB plus passive VB/s. Offline gains use your current offline multiplier and are capped at 8 hours."
            >?</span>
          </div>
          <div class="stat-grid">
            <div class="stat-card"><span class="label">V-Bucks Total</span><span id="earn-vb-total" class="value">0</span></div>
            <div class="stat-card"><span class="label">VB per Click</span><span id="earn-vb-per-click" class="value">0</span></div>
            <div class="stat-card"><span class="label">VB per Second</span><span id="earn-vb-per-second" class="value">0</span></div>
            <div class="stat-card"><span class="label">Net VB/min</span><span id="earn-net-vb-per-minute" class="value">0</span></div>
            <div class="stat-card"><span class="label">Clicks/min (live)</span><span id="earn-clicks-per-minute" class="value">0</span></div>
            <div class="stat-card"><span class="label">Offline Multiplier</span><span id="earn-offline-multiplier" class="value">70%</span></div>
          </div>
          <p class="inline-note">Offline cap: <span id="earn-offline-cap">8h</span></p>
          <button id="vb-click-btn" class="clicker">
            <img src="assets/ui/v-buck-image.png" alt="V-Bucks Clicker">
            <span>Click for V-Bucks</span>
          </button>
          <details id="economy-debug-panel" class="economy-debug hidden">
            <summary>Economy Debug</summary>
            <div class="debug-grid">
              <div class="save-status-row"><span>lastSeenAt</span><strong id="debug-last-seen">-</strong></div>
              <div class="save-status-row"><span>lastTickAt</span><strong id="debug-last-tick">-</strong></div>
              <div class="save-status-row"><span>pendingOfflineVB</span><strong id="debug-pending-offline-vb">0</strong></div>
              <div class="save-status-row"><span>offline_seconds preview</span><strong id="debug-offline-seconds-preview">0</strong></div>
              <div class="save-status-row"><span>invariants</span><strong id="debug-invariants-status">OK</strong></div>
            </div>
          </details>
        </section>

        <section id="panel-shop" class="tab-panel">
          <h2>Shop</h2>
          <div id="shop-items" class="card-list"></div>
        </section>

        <section id="panel-inventory" class="tab-panel">
          <div class="panel-title-row">
            <h2>Inventory</h2>
            <span
              class="help-tip"
              role="button"
              tabindex="0"
              aria-label="Inventory help"
              title="Sell gives 0.75x VB. Convert gives 1.0x Chips. Sold or converted items stay for history and cannot be reused."
            >?</span>
          </div>
          <div class="inventory-summary-grid">
            <div class="stat-card"><span class="label">Total Items</span><span id="inventory-total-items" class="value">0</span></div>
            <div class="stat-card"><span class="label">Unsold Items</span><span id="inventory-unsold-items" class="value">0</span></div>
            <div class="stat-card"><span class="label">Inventory Value</span><span id="inventory-total-value" class="value">0</span></div>
            <div class="stat-card"><span class="label">Potential Sale Value</span><span id="inventory-sale-value" class="value">0</span></div>
          </div>

          <div class="inventory-controls">
            <label>
              Sort
              <select id="inventory-sort">
                <option value="rarity">Rarity</option>
                <option value="value">Value</option>
                <option value="name">Name</option>
              </select>
            </label>
            <button id="inventory-direction-btn">Ascending</button>
            <label class="inventory-search-label">
              Search
              <input id="inventory-search" type="search" placeholder="Search weapon name">
            </label>
            <label class="inventory-multi-toggle">
              <input id="inventory-multi-toggle" type="checkbox">
              Multi-select
            </label>
          </div>

          <div class="inventory-selection-actions">
            <button id="inventory-select-all-page-btn">Select All on Page</button>
            <button id="inventory-clear-selection-btn">Clear Selection</button>
          </div>

          <div id="inventory-selected-summary" class="inventory-selected-summary">
            <div class="save-status-row"><span>Selected Count</span><strong id="inventory-selected-count">0</strong></div>
            <div class="save-status-row"><span>Selected Base Value</span><strong id="inventory-selected-base">0 VB</strong></div>
            <div class="save-status-row"><span>Selected Sell Value</span><strong id="inventory-selected-sell">0 VB</strong></div>
            <div class="save-status-row"><span>Selected Chips Value</span><strong id="inventory-selected-chips">0 Chips</strong></div>
          </div>

          <div class="inventory-bulk-panel">
            <div class="bulk-row">
              <label>
                Sell All Below (VB)
                <input id="inventory-bulk-threshold" type="number" min="0" step="0.01" value="0">
              </label>
              <button id="inventory-bulk-below-btn" class="danger">Sell Below Threshold</button>
            </div>
            <div class="bulk-row">
              <label>
                Sell by Rarity
                <select id="inventory-bulk-rarity">
                  <option value="common">Common</option>
                  <option value="uncommon">Uncommon</option>
                  <option value="rare">Rare</option>
                  <option value="epic">Epic</option>
                  <option value="legendary">Legendary</option>
                  <option value="mythic">Mythic</option>
                </select>
              </label>
              <button id="inventory-bulk-rarity-btn" class="danger">Sell All Common</button>
            </div>
            <p id="inventory-bulk-summary" class="card-meta">No bulk action yet.</p>
          </div>

          <div id="inventory-empty" class="inventory-empty hidden">
            Buy chests in the Shop tab, open them, then manage your weapons here.
          </div>

          <div id="inventory-list" class="inventory-list"></div>
          <div class="inventory-pagination">
            <button id="inventory-prev-btn">Previous</button>
            <span id="inventory-page-label">Page 1 / 1</span>
            <button id="inventory-next-btn">Next</button>
            <label>
              Jump to page
              <input id="inventory-jump-input" type="number" min="1" step="1" value="1">
            </label>
            <button id="inventory-jump-btn">Go</button>
          </div>
        </section>

        <section id="panel-casino" class="tab-panel">
          <div class="panel-title-row">
            <h2>Casino</h2>
            <span
              class="help-tip"
              role="button"
              tabindex="0"
              aria-label="Casino help"
              title="Coinflip pays 1.93x at 50 percent win chance. Slots use weighted symbols with RTP scaled to 96.5 percent. Jackpot odds are proportional to stake."
            >?</span>
          </div>
          <div class="casino-shell">
            <div class="casino-main">
              <section class="casino-header-card">
                <div class="stat-grid">
                  <div class="stat-card"><span class="label">Chips</span><span id="casino-chips" class="value">0</span></div>
                  <div class="stat-card"><span class="label">Max Bet</span><span id="casino-max-bet" class="value">0</span></div>
                  <div class="stat-card"><span class="label">Last Result</span><span id="casino-last-result" class="value">-</span></div>
                </div>
                <div class="casino-header-actions">
                  <button id="casino-convert-selected-btn" class="primary" title="Select items in Inventory tab first">
                    Convert Selected Weapons to Chips
                  </button>
                  <span id="casino-convert-selected-meta" class="card-meta">0 selected</span>
                </div>
              </section>

              <section class="casino-game-tabs">
                <button id="casino-tab-coinflip" class="casino-game-tab active" data-casino-tab="coinflip">
                  <img src="assets/ui/v-buck-image.png" alt="Coinflip icon">
                  <span>Coinflip</span>
                </button>
                <button id="casino-tab-slots" class="casino-game-tab" data-casino-tab="slots">
                  <img src="assets/ui/slot-machine.png" alt="Slots icon">
                  <span>Slots</span>
                </button>
                <button id="casino-tab-jackpot" class="casino-game-tab" data-casino-tab="jackpot">
                  <img src="assets/ui/v-buck-image.png" alt="Jackpot icon">
                  <span>Jackpot</span>
                </button>
              </section>

              <section id="casino-panel-coinflip" class="casino-game-panel active">
                <div class="casino-coinflip-layout">
                  <div class="casino-coinflip-visual">
                    <div id="casino-coinflip-coin" class="casino-coinflip-coin">ðŸª™</div>
                    <p class="card-meta">House edge: <strong>3.5%</strong> | Payout: <strong>1.93x</strong></p>
                  </div>
                  <div class="casino-coinflip-controls">
                    <label for="casino-coinflip-bet">Bet</label>
                    <input id="casino-coinflip-bet" type="number" min="1" step="1" value="100">
                    <div class="casino-choice-row">
                      <button id="casino-coinflip-heads-btn" class="primary">Heads</button>
                      <button id="casino-coinflip-tails-btn">Tails</button>
                    </div>
                    <button id="casino-coinflip-play-btn" class="primary">Play Coinflip</button>
                    <div class="casino-result-grid">
                      <div class="save-status-row"><span>Last Result</span><strong id="casino-coinflip-last-result">-</strong></div>
                      <div class="save-status-row"><span>Streak</span><strong id="casino-coinflip-streak">0</strong></div>
                      <div class="save-status-row"><span>Last Bet</span><strong id="casino-coinflip-last-bet">0</strong></div>
                    </div>
                  </div>
                </div>
              </section>

              <section id="casino-panel-slots" class="casino-game-panel">
                <div class="casino-slots-controls">
                  <label for="casino-slots-bet">Bet</label>
                  <input id="casino-slots-bet" type="number" min="1" step="1" value="50">
                  <button id="casino-slots-max-btn">Max</button>
                  <button id="casino-slots-spin-btn" class="primary">Spin</button>
                  <button id="casino-slots-auto-btn">Auto-spin</button>
                  <button id="casino-slots-stop-btn" class="danger">Stop</button>
                </div>
                <div class="casino-reels">
                  <div id="casino-reel-1" class="casino-reel">â“</div>
                  <div id="casino-reel-2" class="casino-reel">â“</div>
                  <div id="casino-reel-3" class="casino-reel">â“</div>
                </div>
                <div class="casino-result-grid">
                  <div class="save-status-row"><span>Last Symbol</span><strong id="casino-slots-last-symbol">-</strong></div>
                  <div class="save-status-row"><span>Last Win</span><strong id="casino-slots-last-win">0</strong></div>
                  <div class="save-status-row"><span>RTP target</span><strong>96.5%</strong></div>
                </div>
                <button id="casino-slots-table-toggle">Show Payout Table</button>
                <div id="casino-slots-table" class="casino-slots-table hidden"></div>
              </section>

              <section id="casino-panel-jackpot" class="casino-game-panel">
                <div class="casino-jackpot-controls">
                  <label for="casino-jackpot-entry">Entry (min 1000)</label>
                  <input id="casino-jackpot-entry" type="number" min="1000" step="1" value="1000">
                  <button id="casino-jackpot-enter-btn" class="primary">Enter Round</button>
                  <button id="casino-jackpot-start-btn">Start Round</button>
                  <button id="casino-jackpot-play-again-btn">Play Again</button>
                </div>
                <div id="casino-jackpot-wheel" class="casino-jackpot-wheel"></div>
                <div id="casino-jackpot-lobby" class="casino-jackpot-lobby"></div>
                <div class="casino-result-grid">
                  <div class="save-status-row"><span>Last Winner</span><strong id="casino-jackpot-last-winner">-</strong></div>
                  <div class="save-status-row"><span>Total Pot</span><strong id="casino-jackpot-total-pot">0</strong></div>
                  <div class="save-status-row"><span>Your Net</span><strong id="casino-jackpot-player-net">0</strong></div>
                </div>
              </section>

              <div class="casino-pack-row">
                <button data-pack="small" class="chip-pack-btn">Buy Small Chip Pack</button>
                <button data-pack="medium" class="chip-pack-btn">Buy Medium Chip Pack</button>
                <button data-pack="large" class="chip-pack-btn">Buy Large Chip Pack</button>
              </div>
            </div>

            <aside class="casino-log-card">
              <h3>Casino Log</h3>
              <div id="casino-log-list" class="casino-log-list"></div>
            </aside>
          </div>
        </section>

        <section id="panel-upgrades" class="tab-panel">
          <h2>Upgrades</h2>
          <div id="upgrade-items" class="card-list"></div>
          <section class="prestige-panel">
            <h3>Prestige</h3>
            <div class="prestige-grid">
              <div class="stat-card"><span class="label">Current Level</span><span id="prestige-current-level" class="value">1</span></div>
              <div class="stat-card"><span class="label">Prestige Count</span><span id="prestige-count" class="value">0</span></div>
              <div class="stat-card"><span class="label">Prestige Points</span><span id="prestige-points" class="value">0</span></div>
              <div class="stat-card"><span class="label">Points on Prestige</span><span id="prestige-points-gain" class="value">0</span></div>
              <div class="stat-card"><span class="label">XP Multiplier</span><span id="prestige-xp-mult" class="value">x1</span></div>
              <div class="stat-card"><span class="label">After Prestige</span><span id="prestige-next-xp-mult" class="value">x1.1</span></div>
            </div>
            <div class="prestige-summary">
              <p id="prestige-status-line" class="card-meta">Reach level 50 to unlock prestige.</p>
              <p class="card-meta"><strong>Resets:</strong> Level/XP, non-prestige upgrades, shop discount stack, derived click/max bet values.</p>
              <p class="card-meta"><strong>Keeps:</strong> V-Bucks, Chips, inventory, achievements, prestige progress, prestige upgrades.</p>
            </div>
            <button id="prestige-btn" class="danger">Prestige</button>
          </section>
        </section>

        <section id="panel-achievements" class="tab-panel">
          <h2>Achievements</h2>
          <div id="achievement-items" class="card-list"></div>
        </section>

        <section id="panel-settings" class="tab-panel">
          <h2>Settings</h2>
          <div class="settings-sections">
            <section class="settings-card">
              <h3>Audio</h3>
              <div class="settings-list">
                <label class="toggle-row"><span>Sound</span><input id="setting-sound" type="checkbox"></label>
                <label class="toggle-row">
                  <span>Sound Volume <strong id="setting-sound-volume-label">60%</strong></span>
                  <input id="setting-soundVolume" type="range" min="0" max="1" step="0.01">
                </label>
              </div>
              <div class="settings-actions">
                <button id="settings-test-sound-btn">Test Sound</button>
              </div>
            </section>

            <section class="settings-card">
              <h3>Visual</h3>
              <div class="settings-list">
                <label class="toggle-row"><span>Animations</span><input id="setting-animations" type="checkbox"></label>
                <label class="toggle-row"><span>Reduce Motion</span><input id="setting-reduceMotion" type="checkbox"></label>
                <label class="toggle-row"><span>Show Economy Debug Panel</span><input id="setting-showEconomyDebug" type="checkbox"></label>
                <label class="toggle-row"><span>Show Developer QA Panel</span><input id="setting-showDeveloperQA" type="checkbox"></label>
              </div>
            </section>

            <section class="settings-card">
              <h3>Automation</h3>
              <div class="settings-list">
                <label class="toggle-row"><span>Auto Sell Enabled</span><input id="setting-autoSellEnabled" type="checkbox"></label>
                <label class="toggle-row"><span>Auto Sell Threshold (VB)</span><input id="setting-autoSellThreshold" type="number" min="0" step="0.01"></label>
              </div>
              <div class="settings-actions">
                <button id="settings-auto-sell-apply-btn">Apply Now</button>
              </div>
              <p id="settings-auto-sell-preview" class="card-meta">Would sell: 0 items for ~0 VB</p>
              <hr class="settings-separator">
              <div class="settings-list">
                <label class="toggle-row"><span>Auto Open Enabled</span><input id="setting-autoOpenEnabled" type="checkbox"></label>
                <label class="toggle-row">
                  <span>Auto Open Chest Type</span>
                  <select id="setting-autoOpenChestId">
                    <option value="standard">Standard</option>
                    <option value="rare">Rare</option>
                    <option value="freezer">Freezer</option>
                    <option value="henchmen">Henchmen</option>
                    <option value="block">Block</option>
                    <option value="prestige">Prestige</option>
                  </select>
                </label>
                <label class="toggle-row">
                  <span>Auto Open Interval <strong id="setting-auto-open-interval-label">1.2s</strong></span>
                  <input id="setting-autoOpenInterval" type="range" min="200" max="5000" step="100">
                </label>
              </div>
              <div class="settings-actions">
                <button id="settings-auto-open-toggle-btn">Start Auto Open</button>
              </div>
              <p id="settings-auto-open-status" class="card-meta">Auto open is disabled.</p>
            </section>

            <section class="settings-card">
              <h3>Safety</h3>
              <div class="settings-list">
                <label class="toggle-row"><span>Casino Safety Mode</span><input id="setting-casinoSafety" type="checkbox"></label>
              </div>
            </section>

            <section class="settings-card">
              <h3>Data</h3>
              <div class="settings-actions">
                <button id="settings-import-btn">Import Save</button>
                <button id="settings-export-btn">Export Save</button>
                <button id="settings-copy-btn">Copy Save to Clipboard</button>
                <button id="settings-paste-btn">Paste Save from Clipboard</button>
                <button id="settings-restore-backup-btn">Restore Backup</button>
                <button id="settings-reset-btn" class="danger">Reset Game</button>
              </div>
              <div class="debug-grid">
                <div class="save-status-row"><span>Save version</span><strong id="settings-data-version">-</strong></div>
                <div class="save-status-row"><span>Last saved</span><strong id="settings-data-last-saved">-</strong></div>
                <div class="save-status-row"><span>Last seen</span><strong id="settings-data-last-seen">-</strong></div>
                <div class="save-status-row"><span>Playtime</span><strong id="settings-data-playtime">00:00:00</strong></div>
              </div>
            </section>

            <section id="settings-developer-qa-panel" class="settings-card hidden">
              <h3>Developer QA</h3>
              <p class="card-meta">Internal validation tools for balance and system checks.</p>
              <div class="settings-actions settings-qa-actions">
                <button id="settings-qa-give-vb-btn">Give 1,000,000 VB</button>
                <button id="settings-qa-give-chips-btn">Give 1,000,000 Chips</button>
                <button id="settings-qa-give-chests-btn">Give 10 of Each Chest</button>
                <button id="settings-qa-open-50-standard-btn">Open 50 Standard Chests Quickly</button>
                <button id="settings-qa-sim-offline-btn">Simulate 8h Offline</button>
              </div>
            </section>
          </div>
        </section>
      </main>
    </section>
  </div>

  <div id="modal-backdrop" class="modal-backdrop hidden">
    <div class="modal" role="dialog" aria-modal="true" aria-labelledby="modal-title">
      <h3 id="modal-title"></h3>
      <p id="modal-message" class="card-message"></p>
      <p id="modal-error-list" class="modal-error-list hidden"></p>
      <label id="modal-checkbox-row" class="toggle-row hidden">
        <span id="modal-checkbox-label"></span>
        <input id="modal-checkbox" type="checkbox">
      </label>
      <textarea id="modal-input" rows="8"></textarea>
      <div class="modal-actions">
        <button id="modal-cancel-btn">Cancel</button>
        <button id="modal-confirm-btn" class="primary">Confirm</button>
      </div>
    </div>
  </div>

  <div id="chest-open-overlay" class="chest-open-overlay hidden">
    <div class="chest-open-panel" role="dialog" aria-modal="true" aria-label="Chest Opening">
      <div id="chest-opening-stage" class="chest-opening-stage">
        <h3 id="chest-opening-title">Opening...</h3>
        <img id="chest-opening-image" class="chest-opening-image" src="assets/chests/standard-chest.png" alt="Opening Chest">
        <p id="chest-opening-name" class="card-meta">Chest</p>
      </div>
      <div id="chest-reveal-stage" class="chest-reveal-stage hidden">
        <h3>Weapon Revealed</h3>
        <img id="reveal-weapon-icon" class="reveal-weapon-icon" src="assets/ui/v-buck-image.png" alt="Weapon">
        <strong id="reveal-weapon-name">Weapon</strong>
        <span id="reveal-weapon-rarity" class="rarity-badge rarity-common">Common</span>
        <p class="card-meta">Base Value: <strong id="reveal-weapon-value">0 VB</strong></p>
        <div class="chest-reveal-actions">
          <button id="reveal-add-btn" class="primary">Add to Inventory</button>
          <button id="reveal-sell-btn">Sell Now</button>
          <button id="reveal-convert-btn">Convert to Chips</button>
          <button id="reveal-open-again-btn" class="hidden">Open Again</button>
        </div>
      </div>
    </div>
  </div>

  <div id="toast-container" class="toast-container"></div>

  <script type="module" src="src/game.js"></script>
</body>
</html>

```

## File: $file
```css
:root {
  --bg-1: #0d1b2a;
  --bg-2: #102a43;
  --panel: rgba(15, 23, 42, 0.88);
  --panel-border: rgba(125, 211, 252, 0.35);
  --text: #e5f3ff;
  --muted: #9cb8d4;
  --accent: #00d4ff;
  --accent-strong: #00a8cc;
  --success: #4ade80;
  --danger: #f97373;
  --shadow: 0 16px 36px rgba(2, 6, 23, 0.42);
}

*,
*::before,
*::after {
  box-sizing: border-box;
}

html,
body {
  margin: 0;
  min-height: 100%;
}

body {
  font-family: "Trebuchet MS", Verdana, sans-serif;
  color: var(--text);
  background:
    radial-gradient(1000px 600px at 15% -10%, rgba(56, 189, 248, 0.26), transparent 60%),
    radial-gradient(800px 500px at 100% 15%, rgba(56, 189, 248, 0.18), transparent 60%),
    linear-gradient(145deg, var(--bg-1), var(--bg-2));
  overflow-x: hidden;
}

#app {
  width: min(1200px, 100% - 2rem);
  margin: 1rem auto 2rem;
}

.screen {
  animation: fadeIn 260ms ease;
}

.hidden {
  display: none !important;
}

.animations-off * {
  animation: none !important;
  transition: none !important;
}

.startscreen-art {
  display: grid;
  justify-items: center;
  gap: 1rem;
}

.startscreen-title {
  width: min(640px, 90vw);
  filter: drop-shadow(0 8px 20px rgba(0, 0, 0, 0.5));
}

.startscreen-character {
  width: min(420px, 82vw);
  filter: drop-shadow(0 10px 30px rgba(2, 6, 23, 0.75));
}

.startscreen-launcher {
  margin-top: 1rem;
  display: grid;
  gap: 1rem;
  grid-template-columns: minmax(260px, 340px) minmax(0, 1fr);
  align-items: start;
}

.startscreen-actions {
  display: grid;
  gap: 0.75rem;
}

.start-info-panels {
  display: grid;
  gap: 0.75rem;
}

.start-info-card {
  border-radius: 12px;
  background: rgba(2, 6, 23, 0.62);
  border: 1px solid rgba(125, 211, 252, 0.26);
  padding: 0.85rem;
}

.start-info-card h3 {
  margin: 0 0 0.6rem;
}

.save-status-row {
  display: flex;
  justify-content: space-between;
  gap: 0.8rem;
  padding: 0.2rem 0;
}

.card-message {
  margin: 0.65rem 0 0;
  color: var(--muted);
  font-size: 0.9rem;
  min-height: 1.2rem;
  white-space: pre-line;
}

.offline-actions {
  margin-top: 0.7rem;
  display: flex;
  gap: 0.55rem;
}

.game-header {
  background: var(--panel);
  border: 1px solid var(--panel-border);
  border-radius: 14px;
  padding: 1rem;
  box-shadow: var(--shadow);
}

.header-banner {
  width: 100%;
  max-height: 86px;
  object-fit: cover;
  border-radius: 8px;
}

.header-stats {
  margin-top: 0.9rem;
  display: grid;
  gap: 0.75rem;
  grid-template-columns: repeat(4, minmax(0, 1fr));
}

.xp-wrap {
  margin-top: 0.8rem;
}

.xp-text {
  display: flex;
  justify-content: flex-end;
  color: var(--muted);
  font-size: 0.92rem;
}

.xp-bar {
  height: 14px;
  margin-top: 0.35rem;
  background: rgba(2, 6, 23, 0.9);
  border-radius: 99px;
  overflow: hidden;
}

.xp-fill {
  width: 0%;
  height: 100%;
  background: linear-gradient(90deg, #22c55e, #a3e635);
  transition: width 220ms ease;
}

.tab-nav {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
  margin: 1rem 0;
}

.tab-btn {
  border-radius: 10px;
  padding: 0.58rem 0.95rem;
  border: 1px solid rgba(125, 211, 252, 0.35);
  background: rgba(15, 23, 42, 0.75);
}

.tab-btn.active {
  background: rgba(0, 168, 204, 0.34);
  border-color: rgba(103, 232, 249, 0.8);
}

.tab-panels {
  background: var(--panel);
  border: 1px solid var(--panel-border);
  border-radius: 14px;
  padding: 1rem;
  box-shadow: var(--shadow);
}

.tab-panel {
  display: none;
}

.tab-panel.active {
  display: block;
}

.stat-grid {
  display: grid;
  gap: 0.75rem;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
}

.stat-card {
  background: rgba(2, 6, 23, 0.6);
  border: 1px solid rgba(125, 211, 252, 0.25);
  border-radius: 10px;
  padding: 0.65rem 0.75rem;
  min-height: 72px;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.label {
  color: var(--muted);
  font-size: 0.9rem;
}

.value {
  font-weight: 700;
  font-size: 1.06rem;
}

.clicker {
  margin-top: 1rem;
  width: min(320px, 100%);
  padding: 0.75rem;
  display: grid;
  gap: 0.6rem;
  justify-items: center;
  position: relative;
  overflow: hidden;
}

.clicker img {
  width: 130px;
  height: 130px;
  object-fit: contain;
}

.click-feedback-pulse {
  transform: scale(0.99);
}

.click-floating-text {
  position: absolute;
  bottom: 36%;
  transform: translateX(-50%);
  color: #67e8f9;
  font-weight: 700;
  font-size: 0.9rem;
  text-shadow: 0 2px 4px rgba(2, 6, 23, 0.75);
  pointer-events: none;
  animation: clickFloatAnim 720ms ease-out forwards;
}

.click-particle {
  position: absolute;
  width: 6px;
  height: 6px;
  border-radius: 999px;
  background: rgba(34, 211, 238, 0.92);
  box-shadow: 0 0 8px rgba(103, 232, 249, 0.95);
  pointer-events: none;
  animation: clickParticleAnim 580ms ease-out forwards;
}

.inline-note {
  margin: 0.6rem 0 0;
  color: var(--muted);
}

.panel-title-row {
  display: flex;
  align-items: center;
  gap: 0.55rem;
  justify-content: flex-start;
}

.panel-title-row h2,
.panel-title-row h3 {
  margin: 0;
}

.help-tip {
  display: inline-grid;
  place-items: center;
  width: 1.15rem;
  height: 1.15rem;
  border-radius: 999px;
  border: 1px solid rgba(125, 211, 252, 0.55);
  color: var(--muted);
  font-size: 0.75rem;
  font-weight: 700;
  line-height: 1;
  cursor: help;
  user-select: none;
}

.help-tip:focus-visible {
  outline: 2px solid rgba(34, 211, 238, 0.85);
  outline-offset: 2px;
}

.economy-debug {
  margin-top: 0.85rem;
  border: 1px solid rgba(125, 211, 252, 0.25);
  border-radius: 10px;
  padding: 0.55rem 0.75rem;
  background: rgba(2, 6, 23, 0.52);
}

.economy-debug > summary {
  cursor: pointer;
  font-weight: 700;
}

.debug-grid {
  margin-top: 0.5rem;
  display: grid;
  gap: 0.2rem;
}

.card-list {
  display: grid;
  gap: 0.75rem;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
}

.shop-tab-shell {
  display: grid;
  gap: 0.75rem;
}

.shop-tab-header {
  border: 1px solid rgba(125, 211, 252, 0.28);
  border-radius: 10px;
  overflow: hidden;
  background: rgba(2, 6, 23, 0.58);
}

.shop-tab-banner {
  width: 100%;
  max-height: 100px;
  object-fit: cover;
  display: block;
}

.shop-layout {
  display: grid;
  gap: 0.75rem;
  grid-template-columns: minmax(0, 2fr) minmax(280px, 1fr);
}

.shop-chest-grid {
  display: grid;
  gap: 0.75rem;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
}

.shop-chest-card {
  position: relative;
  border-radius: 12px;
  background: rgba(2, 6, 23, 0.62);
  border: 1px solid rgba(125, 211, 252, 0.26);
  padding: 0.75rem;
  display: grid;
  gap: 0.45rem;
  overflow: hidden;
}

.shop-chest-card h4 {
  margin: 0.2rem 0 0;
}

.shop-chest-image {
  width: 100%;
  height: 120px;
  object-fit: contain;
  border-radius: 8px;
  background: rgba(15, 23, 42, 0.72);
}

.shop-price-row {
  display: flex;
  justify-content: space-between;
  gap: 0.6rem;
  color: var(--muted);
  font-size: 0.92rem;
}

.shop-price-row strong {
  color: var(--text);
}

.shop-price-row img {
  width: 16px;
  height: 16px;
  vertical-align: -3px;
}

.shop-owned-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 0.55rem;
}

.shop-buy-reason {
  min-height: 1.1rem;
  margin: 0;
  color: var(--muted);
  font-size: 0.88rem;
}

.shop-cooldown-overlay {
  position: absolute;
  inset: 0 auto auto 0;
  width: 100%;
  height: 34px;
  background: rgba(2, 6, 23, 0.65);
  pointer-events: none;
  border-bottom: 1px solid rgba(125, 211, 252, 0.24);
}

.shop-cooldown-bar {
  height: 100%;
  width: 0%;
  background: linear-gradient(90deg, rgba(251, 191, 36, 0.35), rgba(249, 115, 22, 0.4));
  transition: width 120ms linear;
}

.shop-cooldown-text {
  position: absolute;
  inset: 0;
  display: grid;
  place-items: center;
  font-weight: 700;
  font-size: 0.9rem;
}

.shop-side-panels {
  display: grid;
  gap: 0.75rem;
}

.shop-side-card {
  border-radius: 12px;
  background: rgba(2, 6, 23, 0.62);
  border: 1px solid rgba(125, 211, 252, 0.26);
  padding: 0.75rem;
  display: grid;
  gap: 0.5rem;
}

.shop-side-card h3 {
  margin: 0;
}

.shop-discount-list,
.shop-owned-list,
.shop-open-log {
  display: grid;
  gap: 0.45rem;
}

.shop-discount-row,
.shop-log-entry {
  display: flex;
  justify-content: space-between;
  gap: 0.6rem;
  font-size: 0.9rem;
}

.shop-owned-entry {
  display: grid;
  gap: 0.4rem;
  border-radius: 10px;
  border: 1px solid rgba(125, 211, 252, 0.18);
  background: rgba(15, 23, 42, 0.6);
  padding: 0.5rem;
}

.shop-discount-details {
  border-radius: 10px;
  border: 1px solid rgba(125, 211, 252, 0.2);
  padding: 0.45rem 0.55rem;
  background: rgba(15, 23, 42, 0.58);
}

.card {
  border-radius: 12px;
  background: rgba(2, 6, 23, 0.62);
  border: 1px solid rgba(125, 211, 252, 0.26);
  padding: 0.85rem;
  display: grid;
  gap: 0.55rem;
}

.upgrades-shell {
  display: grid;
  grid-template-columns: minmax(220px, 280px) minmax(0, 1fr);
  gap: 0.8rem;
}

.upgrade-category-nav {
  display: grid;
  gap: 0.55rem;
  align-content: start;
  border-radius: 12px;
  border: 1px solid rgba(125, 211, 252, 0.22);
  background: rgba(2, 6, 23, 0.58);
  padding: 0.65rem;
  max-height: 520px;
  overflow-y: auto;
}

.upgrade-category-btn {
  text-align: left;
  min-height: 40px;
}

.upgrade-category-btn.active {
  background: rgba(0, 168, 204, 0.33);
  border-color: rgba(34, 211, 238, 0.9);
}

.upgrades-main {
  display: grid;
  gap: 0.7rem;
}

.upgrades-summary {
  border-radius: 12px;
  border: 1px solid rgba(125, 211, 252, 0.24);
  background: rgba(2, 6, 23, 0.58);
  padding: 0.7rem;
  display: grid;
  gap: 0.35rem;
}

.upgrades-summary h3 {
  margin: 0 0 0.2rem;
}

.upgrades-category-header {
  border-radius: 10px;
  border: 1px solid rgba(125, 211, 252, 0.2);
  background: rgba(2, 6, 23, 0.5);
  padding: 0.55rem 0.7rem;
}

.upgrades-category-header h3 {
  margin: 0;
}

.upgrade-cards-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 0.7rem;
}

.upgrade-card {
  border-radius: 12px;
  border: 1px solid rgba(125, 211, 252, 0.24);
  background: rgba(2, 6, 23, 0.62);
  padding: 0.65rem;
  display: grid;
  gap: 0.45rem;
  align-content: start;
}

.upgrade-card h4 {
  margin: 0.1rem 0 0;
}

.upgrade-icon {
  width: 100%;
  height: 94px;
  object-fit: contain;
  border-radius: 8px;
  background: rgba(15, 23, 42, 0.72);
  border: 1px solid rgba(125, 211, 252, 0.2);
  padding: 0.35rem;
}

.upgrade-level {
  margin: 0;
  font-weight: 700;
  color: var(--text);
  font-size: 0.9rem;
}

.upgrade-effect {
  margin: 0;
  color: var(--muted);
  font-size: 0.88rem;
}

.upgrade-reason {
  margin: 0;
  min-height: 1rem;
  color: var(--danger);
  font-size: 0.84rem;
}

.upgrade-card.is-locked {
  border-color: rgba(250, 204, 21, 0.5);
}

.upgrade-card.is-maxed {
  border-color: rgba(74, 222, 128, 0.5);
}

.achievements-shell {
  display: grid;
  gap: 0.75rem;
}

.achievements-header {
  border-radius: 12px;
  border: 1px solid rgba(125, 211, 252, 0.24);
  background: rgba(2, 6, 23, 0.58);
  padding: 0.75rem;
  display: grid;
  gap: 0.55rem;
}

.achievements-header h3 {
  margin: 0;
}

.achievements-overall {
  display: grid;
  gap: 0.4rem;
}

.achievements-overall-line {
  display: flex;
  justify-content: space-between;
  gap: 0.8rem;
  align-items: center;
  font-size: 0.95rem;
}

.achievements-overall-line span {
  color: var(--muted);
  font-weight: 700;
}

.achievements-overall-bar {
  height: 12px;
  border-radius: 999px;
  overflow: hidden;
  background: rgba(15, 23, 42, 0.86);
  border: 1px solid rgba(125, 211, 252, 0.24);
}

.achievements-overall-fill {
  width: 0%;
  height: 100%;
  background: linear-gradient(90deg, #22c55e, #84cc16);
  transition: width 180ms ease;
}

.achievement-filters {
  display: flex;
  flex-wrap: wrap;
  gap: 0.55rem;
}

.achievement-filters button.active {
  background: rgba(0, 168, 204, 0.33);
  border-color: rgba(34, 211, 238, 0.9);
}

.achievement-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 0.7rem;
}

.achievement-card {
  border-radius: 12px;
  border: 1px solid rgba(125, 211, 252, 0.22);
  background: rgba(2, 6, 23, 0.6);
  padding: 0.7rem;
  display: grid;
  gap: 0.5rem;
  cursor: pointer;
}

.achievement-card:hover {
  border-color: rgba(103, 232, 249, 0.9);
}

.achievement-card-header {
  display: flex;
  justify-content: space-between;
  gap: 0.5rem;
  align-items: start;
}

.achievement-card-header h4 {
  margin: 0;
  font-size: 1rem;
}

.achievement-status-badge {
  border-radius: 999px;
  border: 1px solid rgba(148, 163, 184, 0.42);
  padding: 0.12rem 0.5rem;
  font-size: 0.74rem;
  font-weight: 700;
  letter-spacing: 0.02em;
  white-space: nowrap;
}

.achievement-status-badge.in_progress {
  border-color: rgba(96, 165, 250, 0.55);
  background: rgba(59, 130, 246, 0.18);
}

.achievement-status-badge.claimable {
  border-color: rgba(74, 222, 128, 0.68);
  background: rgba(34, 197, 94, 0.2);
}

.achievement-status-badge.completed {
  border-color: rgba(148, 163, 184, 0.58);
  background: rgba(100, 116, 139, 0.2);
}

.achievement-progress-text {
  margin: 0;
  font-weight: 700;
  color: var(--text);
  font-size: 0.88rem;
}

.achievement-progress-bar {
  height: 10px;
  border-radius: 999px;
  overflow: hidden;
  background: rgba(15, 23, 42, 0.86);
  border: 1px solid rgba(125, 211, 252, 0.22);
}

.achievement-progress-fill {
  width: 0%;
  height: 100%;
  background: linear-gradient(90deg, #38bdf8, #22d3ee);
}

.achievement-completed {
  opacity: 0.88;
}

.achievement-claimable {
  border-color: rgba(74, 222, 128, 0.62);
}

.achievement-completed button {
  border-color: rgba(148, 163, 184, 0.5);
  background: rgba(100, 116, 139, 0.22);
}

.card-header {
  display: flex;
  justify-content: space-between;
  gap: 0.4rem;
  align-items: center;
}

.card-header h4 {
  margin: 0;
  font-size: 1rem;
}

.card-meta {
  color: var(--muted);
  font-size: 0.88rem;
}

.inventory-controls,
.casino-controls,
.settings-actions,
.casino-pack-row {
  margin-bottom: 0.8rem;
  display: flex;
  flex-wrap: wrap;
  gap: 0.6rem;
  align-items: center;
}

.inventory-summary-grid {
  display: grid;
  gap: 0.7rem;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  margin-bottom: 0.85rem;
}

.inventory-controls {
  align-items: end;
}

.inventory-search-label {
  min-width: 220px;
}

.inventory-search-label input {
  width: 100%;
}

.inventory-multi-toggle {
  display: inline-flex;
  gap: 0.45rem;
  align-items: center;
}

.inventory-selection-actions {
  margin-bottom: 0.7rem;
  display: flex;
  flex-wrap: wrap;
  gap: 0.55rem;
}

.inventory-selected-summary {
  margin-bottom: 0.75rem;
  border: 1px solid rgba(125, 211, 252, 0.24);
  border-radius: 10px;
  background: rgba(2, 6, 23, 0.56);
  padding: 0.55rem 0.75rem;
}

.inventory-bulk-panel {
  margin-bottom: 0.8rem;
  border: 1px solid rgba(125, 211, 252, 0.24);
  border-radius: 10px;
  background: rgba(2, 6, 23, 0.56);
  padding: 0.65rem;
  display: grid;
  gap: 0.65rem;
}

.bulk-row {
  display: flex;
  flex-wrap: wrap;
  gap: 0.6rem;
  align-items: end;
}

.bulk-row label {
  min-width: 220px;
}

.bulk-row input,
.bulk-row select {
  width: 100%;
}

.inventory-empty {
  margin: 0 0 0.75rem;
  border-radius: 10px;
  border: 1px dashed rgba(125, 211, 252, 0.35);
  background: rgba(2, 6, 23, 0.5);
  padding: 0.7rem 0.8rem;
  color: var(--muted);
}

.inventory-list {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(230px, 1fr));
  gap: 0.7rem;
  min-height: 180px;
}

.inventory-item {
  position: relative;
  border-radius: 10px;
  background: rgba(2, 6, 23, 0.6);
  border: 1px solid rgba(125, 211, 252, 0.2);
  padding: 0.6rem;
  display: grid;
  gap: 0.4rem;
}

.inventory-item.is-inactive {
  opacity: 0.8;
}

.inventory-item img {
  width: 100%;
  height: 96px;
  object-fit: contain;
  border-radius: 8px;
  background: rgba(15, 23, 42, 0.8);
}

.inventory-meta {
  display: grid;
  gap: 0.2rem;
  font-size: 0.78rem;
  color: var(--muted);
}

.inventory-card-actions {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 0.5rem;
}

.inventory-card-actions button {
  min-height: 36px;
  padding-inline: 0.45rem;
}

.inventory-select-checkbox {
  justify-self: start;
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  font-size: 0.82rem;
  color: var(--muted);
}

.inventory-ribbon {
  position: absolute;
  top: 0.45rem;
  right: 0.45rem;
  border-radius: 999px;
  padding: 0.14rem 0.5rem;
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.03em;
  border: 1px solid rgba(148, 163, 184, 0.4);
}

.inventory-ribbon.sold {
  background: rgba(248, 113, 113, 0.2);
  border-color: rgba(248, 113, 113, 0.7);
}

.inventory-ribbon.chips {
  background: rgba(56, 189, 248, 0.2);
  border-color: rgba(56, 189, 248, 0.72);
}

.rarity-border-common {
  border-color: rgba(148, 163, 184, 0.55);
}

.rarity-border-uncommon {
  border-color: rgba(34, 197, 94, 0.58);
}

.rarity-border-rare {
  border-color: rgba(59, 130, 246, 0.62);
}

.rarity-border-epic {
  border-color: rgba(168, 85, 247, 0.64);
}

.rarity-border-legendary {
  border-color: rgba(245, 158, 11, 0.64);
}

.rarity-border-mythic {
  border-color: rgba(250, 204, 21, 0.68);
}

.inventory-pagination {
  margin-top: 0.75rem;
  display: flex;
  gap: 0.7rem;
  align-items: center;
  flex-wrap: wrap;
}

.inventory-pagination label {
  min-width: 120px;
}

.inventory-pagination input {
  width: 100%;
}

.casino-shell {
  display: grid;
  gap: 0.8rem;
  grid-template-columns: minmax(0, 2fr) minmax(260px, 1fr);
}

.casino-main {
  display: grid;
  gap: 0.8rem;
}

.casino-header-card,
.casino-log-card {
  border-radius: 12px;
  background: rgba(2, 6, 23, 0.62);
  border: 1px solid rgba(125, 211, 252, 0.26);
  padding: 0.75rem;
}

.casino-header-actions {
  margin-top: 0.65rem;
  display: flex;
  flex-wrap: wrap;
  gap: 0.6rem;
  align-items: center;
}

.casino-game-tabs {
  display: grid;
  gap: 0.55rem;
  grid-template-columns: repeat(3, minmax(0, 1fr));
}

.casino-game-tab {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.45rem;
}

.casino-game-tab img {
  width: 24px;
  height: 24px;
  object-fit: contain;
}

.casino-game-tab.active {
  background: rgba(0, 168, 204, 0.33);
  border-color: rgba(34, 211, 238, 0.9);
}

.casino-game-panel {
  display: none;
  border-radius: 12px;
  background: rgba(2, 6, 23, 0.62);
  border: 1px solid rgba(125, 211, 252, 0.26);
  padding: 0.75rem;
}

.casino-game-panel.active {
  display: grid;
  gap: 0.65rem;
}

.casino-coinflip-layout {
  display: grid;
  gap: 0.7rem;
  grid-template-columns: minmax(150px, 240px) minmax(0, 1fr);
}

.casino-coinflip-visual {
  display: grid;
  gap: 0.5rem;
  justify-items: center;
  align-content: start;
}

.casino-coinflip-coin {
  width: 120px;
  height: 120px;
  border-radius: 999px;
  display: grid;
  place-items: center;
  font-size: 3rem;
  border: 1px solid rgba(125, 211, 252, 0.35);
  background: radial-gradient(circle at 35% 35%, rgba(250, 204, 21, 0.92), rgba(245, 158, 11, 0.45));
}

.casino-coinflip-coin.flipping {
  animation: coinFlipAnim 680ms linear;
}

.casino-coinflip-controls {
  display: grid;
  gap: 0.55rem;
  align-content: start;
}

.casino-choice-row {
  display: flex;
  gap: 0.55rem;
}

.casino-choice-row button.active {
  background: rgba(0, 168, 204, 0.33);
  border-color: rgba(34, 211, 238, 0.9);
}

.casino-result-grid {
  border-radius: 10px;
  border: 1px solid rgba(125, 211, 252, 0.2);
  background: rgba(15, 23, 42, 0.58);
  padding: 0.45rem 0.55rem;
}

.casino-slots-controls,
.casino-jackpot-controls {
  display: flex;
  flex-wrap: wrap;
  gap: 0.55rem;
  align-items: end;
}

.casino-reels {
  display: grid;
  gap: 0.6rem;
  grid-template-columns: repeat(3, minmax(0, 1fr));
}

.casino-reel {
  min-height: 86px;
  border-radius: 12px;
  border: 1px solid rgba(125, 211, 252, 0.25);
  background: rgba(15, 23, 42, 0.72);
  display: grid;
  place-items: center;
  font-size: 2rem;
  font-weight: 700;
}

.casino-reel.spinning {
  animation: reelSpin 220ms linear infinite;
}

.casino-slots-table {
  border-radius: 10px;
  border: 1px solid rgba(125, 211, 252, 0.2);
  background: rgba(15, 23, 42, 0.58);
  padding: 0.5rem;
  display: grid;
  gap: 0.35rem;
}

.casino-slots-row {
  display: grid;
  grid-template-columns: minmax(0, 1.2fr) minmax(0, 1fr) minmax(0, 1fr) minmax(0, 1fr);
  gap: 0.4rem;
  font-size: 0.88rem;
}

.casino-jackpot-wheel {
  border-radius: 12px;
  border: 1px solid rgba(125, 211, 252, 0.25);
  background: rgba(15, 23, 42, 0.72);
  min-height: 66px;
  padding: 0.45rem;
  display: flex;
  align-items: stretch;
  gap: 2px;
  overflow: hidden;
}

.casino-wheel-segment {
  min-width: 2px;
  border-radius: 4px;
  transition: transform 120ms linear;
}

.casino-wheel-segment.is-winner {
  outline: 2px solid rgba(250, 204, 21, 0.9);
  transform: translateY(-2px);
}

.casino-wheel-spinning .casino-wheel-segment {
  animation: wheelPulse 140ms linear infinite;
}

.casino-jackpot-lobby {
  display: grid;
  gap: 0.45rem;
}

.casino-jackpot-row {
  border-radius: 10px;
  border: 1px solid rgba(125, 211, 252, 0.18);
  background: rgba(15, 23, 42, 0.58);
  padding: 0.45rem 0.55rem;
  display: flex;
  justify-content: space-between;
  gap: 0.6rem;
  font-size: 0.88rem;
}

.casino-log-card {
  display: grid;
  gap: 0.55rem;
  align-content: start;
}

.casino-log-card h3 {
  margin: 0;
}

.casino-log-list {
  display: grid;
  gap: 0.45rem;
  max-height: 560px;
  overflow-y: auto;
}

.casino-log-entry {
  border-radius: 10px;
  border: 1px solid rgba(125, 211, 252, 0.18);
  background: rgba(15, 23, 42, 0.56);
  padding: 0.45rem 0.55rem;
  display: grid;
  gap: 0.25rem;
  font-size: 0.82rem;
}

.prestige-panel {
  margin-top: 1rem;
  border-radius: 12px;
  border: 1px solid rgba(125, 211, 252, 0.24);
  background: rgba(2, 6, 23, 0.6);
  padding: 0.75rem;
  display: grid;
  gap: 0.7rem;
}

.prestige-panel h3 {
  margin: 0;
}

.prestige-grid {
  display: grid;
  gap: 0.65rem;
  grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
}

.prestige-summary {
  display: grid;
  gap: 0.25rem;
}

.settings-list {
  display: grid;
  gap: 0.65rem;
}

.settings-sections {
  display: grid;
  gap: 0.8rem;
}

.settings-card {
  border: 1px solid rgba(125, 211, 252, 0.22);
  border-radius: 12px;
  background: rgba(2, 6, 23, 0.55);
  padding: 0.75rem;
  display: grid;
  gap: 0.65rem;
}

.settings-card h3 {
  margin: 0;
}

.settings-card .settings-actions {
  margin-bottom: 0;
}

.settings-qa-actions {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 0.55rem;
}

.settings-separator {
  width: 100%;
  border: 0;
  border-top: 1px solid rgba(125, 211, 252, 0.2);
  margin: 0.1rem 0 0.2rem;
}

.toggle-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  border: 1px solid rgba(125, 211, 252, 0.22);
  border-radius: 10px;
  background: rgba(2, 6, 23, 0.55);
  padding: 0.65rem;
  gap: 1rem;
}

button,
input,
select,
textarea {
  font: inherit;
  color: var(--text);
}

button,
select,
input,
textarea {
  border-radius: 10px;
  border: 1px solid rgba(125, 211, 252, 0.32);
  background: rgba(2, 6, 23, 0.75);
  padding: 0.52rem 0.75rem;
}

button {
  cursor: pointer;
  transition: transform 120ms ease, background-color 120ms ease, border-color 120ms ease;
}

button:hover:not(:disabled) {
  transform: translateY(-1px);
  background: rgba(8, 47, 73, 0.85);
  border-color: rgba(103, 232, 249, 0.9);
}

button:disabled {
  cursor: not-allowed;
  opacity: 0.46;
  filter: grayscale(0.2);
}

.primary {
  background: rgba(0, 168, 204, 0.33);
  border-color: rgba(34, 211, 238, 0.9);
}

.danger {
  background: rgba(220, 38, 38, 0.27);
  border-color: rgba(248, 113, 113, 0.82);
}

.modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(2, 6, 23, 0.78);
  display: grid;
  place-items: center;
  padding: 1rem;
  z-index: 40;
}

.modal {
  width: min(640px, 100%);
  background: linear-gradient(160deg, rgba(15, 23, 42, 0.98), rgba(8, 47, 73, 0.9));
  border: 1px solid rgba(125, 211, 252, 0.45);
  border-radius: 14px;
  box-shadow: var(--shadow);
  padding: 1rem;
}

.integrity-backdrop {
  position: fixed;
  inset: 0;
  z-index: 1000;
  display: grid;
  place-items: center;
  padding: 1rem;
  background: rgba(2, 6, 23, 0.9);
}

.integrity-modal {
  width: min(920px, 96vw);
  max-height: 92vh;
  overflow: auto;
  border-radius: 12px;
  border: 1px solid rgba(248, 113, 113, 0.7);
  background: rgba(15, 23, 42, 0.97);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.5);
  padding: 1rem;
}

.integrity-modal h2 {
  margin: 0 0 0.45rem;
  color: #fecaca;
}

.integrity-modal p {
  margin: 0 0 0.7rem;
  color: var(--muted);
}

.integrity-errors {
  margin: 0;
  padding: 0.7rem;
  border-radius: 10px;
  border: 1px solid rgba(248, 113, 113, 0.5);
  background: rgba(2, 6, 23, 0.9);
  color: #fee2e2;
  font-size: 0.86rem;
  line-height: 1.38;
  white-space: pre-wrap;
}

.modal textarea {
  width: 100%;
  min-height: 220px;
  margin-top: 0.55rem;
  resize: vertical;
}

.modal textarea.hidden {
  display: none;
}

.modal-error-list {
  margin: 0.45rem 0 0;
  color: var(--danger);
  border: 1px solid rgba(248, 113, 113, 0.5);
  border-radius: 10px;
  background: rgba(127, 29, 29, 0.2);
  padding: 0.55rem 0.65rem;
  white-space: pre-line;
  max-height: 180px;
  overflow: auto;
}

.modal-actions {
  margin-top: 0.75rem;
  display: flex;
  justify-content: flex-end;
  gap: 0.55rem;
}

.toast-container {
  position: fixed;
  right: 0.8rem;
  bottom: 0.8rem;
  display: grid;
  gap: 0.45rem;
  z-index: 60;
}

.toast {
  min-width: 220px;
  max-width: 360px;
  border-radius: 10px;
  border: 1px solid rgba(125, 211, 252, 0.42);
  background: rgba(2, 6, 23, 0.92);
  padding: 0.6rem 0.75rem;
  box-shadow: var(--shadow);
}

.toast.success {
  border-color: rgba(74, 222, 128, 0.7);
}

.toast.error {
  border-color: rgba(248, 113, 113, 0.7);
}

.toast.warning {
  border-color: rgba(251, 191, 36, 0.72);
}

.rarity-badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 24px;
  padding: 0.2rem 0.55rem;
  border-radius: 999px;
  font-size: 0.78rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.02em;
  border: 1px solid rgba(148, 163, 184, 0.35);
  color: #f8fafc;
  background: rgba(51, 65, 85, 0.45);
}

.rarity-common {
  border-color: rgba(148, 163, 184, 0.7);
  background: rgba(148, 163, 184, 0.25);
}

.rarity-uncommon {
  border-color: rgba(34, 197, 94, 0.8);
  background: rgba(34, 197, 94, 0.2);
}

.rarity-rare {
  border-color: rgba(59, 130, 246, 0.85);
  background: rgba(59, 130, 246, 0.2);
}

.rarity-epic {
  border-color: rgba(168, 85, 247, 0.88);
  background: rgba(168, 85, 247, 0.22);
}

.rarity-legendary {
  border-color: rgba(245, 158, 11, 0.88);
  background: rgba(245, 158, 11, 0.24);
}

.rarity-mythic {
  border-color: rgba(250, 204, 21, 0.92);
  background: rgba(250, 204, 21, 0.26);
}

.shop-drop-entry {
  border-radius: 10px;
  border: 1px solid rgba(125, 211, 252, 0.18);
  background: rgba(15, 23, 42, 0.52);
  padding: 0.5rem;
  display: grid;
  gap: 0.45rem;
}

.shop-drop-main {
  display: grid;
  gap: 0.3rem;
  font-size: 0.84rem;
}

.chest-open-overlay {
  position: fixed;
  inset: 0;
  background: rgba(2, 6, 23, 0.82);
  display: grid;
  place-items: center;
  padding: 1rem;
  z-index: 70;
}

.chest-open-panel {
  width: min(560px, 100%);
  border-radius: 14px;
  border: 1px solid rgba(125, 211, 252, 0.45);
  background: linear-gradient(165deg, rgba(15, 23, 42, 0.98), rgba(8, 47, 73, 0.92));
  box-shadow: var(--shadow);
  padding: 1rem;
}

.chest-opening-stage,
.chest-reveal-stage {
  display: grid;
  justify-items: center;
  gap: 0.55rem;
  text-align: center;
}

.chest-opening-stage h3,
.chest-reveal-stage h3 {
  margin: 0;
}

.chest-opening-image,
.reveal-weapon-icon {
  width: min(260px, 100%);
  height: 170px;
  object-fit: contain;
  border-radius: 10px;
  background: rgba(15, 23, 42, 0.74);
  border: 1px solid rgba(125, 211, 252, 0.28);
}

.chest-opening-image.is-opening {
  animation: chestShake 0.9s ease, chestGlow 0.9s ease;
}

.chest-reveal-actions {
  margin-top: 0.2rem;
  width: 100%;
  display: grid;
  gap: 0.55rem;
  grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(8px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes chestShake {
  0% { transform: translateX(0) rotate(0deg); }
  20% { transform: translateX(-6px) rotate(-2deg); }
  40% { transform: translateX(7px) rotate(2deg); }
  60% { transform: translateX(-5px) rotate(-1.2deg); }
  80% { transform: translateX(4px) rotate(1deg); }
  100% { transform: translateX(0) rotate(0deg); }
}

@keyframes chestGlow {
  0% { box-shadow: 0 0 0 rgba(56, 189, 248, 0); }
  45% { box-shadow: 0 0 28px rgba(56, 189, 248, 0.48); }
  100% { box-shadow: 0 0 0 rgba(56, 189, 248, 0); }
}

@keyframes coinFlipAnim {
  from { transform: rotateY(0deg); }
  to { transform: rotateY(1080deg); }
}

@keyframes clickFloatAnim {
  0% {
    opacity: 0;
    transform: translate(-50%, 10px) scale(0.92);
  }

  20% {
    opacity: 1;
  }

  100% {
    opacity: 0;
    transform: translate(-50%, -34px) scale(1);
  }
}

@keyframes clickParticleAnim {
  0% {
    opacity: 0.9;
    transform: translate(0, 0) scale(1);
  }

  100% {
    opacity: 0;
    transform: translate(var(--dx), var(--dy)) scale(0.35);
  }
}

@keyframes reelSpin {
  from { transform: translateY(0); }
  to { transform: translateY(-4px); }
}

@keyframes wheelPulse {
  from { opacity: 0.65; }
  to { opacity: 1; }
}

@media (max-width: 860px) {
  #app {
    width: min(100% - 1rem, 100%);
    margin-top: 0.6rem;
  }

  .startscreen-launcher {
    grid-template-columns: 1fr;
  }

  .header-stats {
    grid-template-columns: 1fr;
  }

  .shop-layout {
    grid-template-columns: 1fr;
  }

  .upgrades-shell {
    grid-template-columns: 1fr;
  }

  .upgrade-category-nav {
    max-height: none;
  }

  .casino-shell {
    grid-template-columns: 1fr;
  }

  .casino-coinflip-layout {
    grid-template-columns: 1fr;
  }

  .casino-game-tabs {
    grid-template-columns: 1fr;
  }

  .tab-nav {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .tab-btn {
    width: 100%;
  }
}

```

## File: $file
```js
export const OFFLINE_MULTIPLIER_BASE = 0.7;

export const META_DEFAULTS = {
  lastTickAt: 0,
  pendingOfflineVB: 0,
  pendingOfflineSeconds: 0,
  pendingOfflineMultiplier: OFFLINE_MULTIPLIER_BASE,
  clockWarningShownAt: 0,
  playtimeMs: 0,
  sessionStartedAt: 0
};

export const STATS_DEFAULTS = {
  totalOfflineVB: 0,
  totalDrops: 0,
  totalVBEarnedFromSales: 0,
  totalChipsFromConversions: 0,
  totalXPFromClicks: 0,
  totalXPFromChests: 0,
  totalXPFromCasino: 0,
  achievementsClaimedCount: 0,
  totalAchievementVB: 0,
  totalAchievementChips: 0
};

export const PRESTIGE_CONFIG = {
  unlockLevel: 50,
  xpMultiplierPerPrestige: 1.1,
  basePointsAtUnlock: 1,
  pointsStepLevels: 10
};

export const SETTINGS_DEFAULTS = {
  showEconomyDebug: false,
  showDeveloperQA: false,
  soundVolume: 0.6,
  autoOpenChestId: "standard",
  autoOpenIntervalMs: 1200,
  reduceMotion: false
};

export const CASINO_CONFIG = {
  baseMaxBet: 100000,
  safety: {
    chipsFractionThreshold: 0.25,
    absoluteThreshold: 50000,
    autoSpinPreviewSpins: 10
  },
  coinflip: {
    winChance: 0.5,
    payoutMultiplier: 1.93,
    houseEdgeDisplay: 0.035
  },
  slots: {
    rtpTarget: 0.965
  },
  jackpot: {
    maxParticipants: 10,
    wheelSlots: 100,
    minEntryChips: 1000
  }
};

export const CASINO_STATS_DEFAULTS = {
  coinflipPlays: 0,
  coinflipWins: 0,
  slotsPlays: 0,
  slotsTotalWon: 0,
  jackpotPlays: 0,
  jackpotWins: 0
};

export const COINFLIP_CONFIG = {
  winChance: CASINO_CONFIG.coinflip.winChance,
  payoutMultiplier: CASINO_CONFIG.coinflip.payoutMultiplier,
  houseEdgeDisplay: CASINO_CONFIG.coinflip.houseEdgeDisplay
};

export const SLOT_SYMBOL_TABLE = [
  { id: "bandages", name: "Bandages", payoutMultiplier: 2, probability: 0.131, symbol: "🩹" },
  { id: "mini_shield", name: "Mini Shield", payoutMultiplier: 3, probability: 0.089, symbol: "🧪" },
  { id: "big_pots", name: "Big Pots", payoutMultiplier: 5, probability: 0.056, symbol: "🛡️" },
  { id: "medkits", name: "Medkits", payoutMultiplier: 8, probability: 0.032, symbol: "🩺" },
  { id: "slurp_juice", name: "Slurp Juice", payoutMultiplier: 10, probability: 0.015, symbol: "🧴" },
  { id: "chug_splash", name: "Chug Splash", payoutMultiplier: 12, probability: 0.008, symbol: "💦" },
  { id: "floppers", name: "Floppers", payoutMultiplier: 15, probability: 0.005, symbol: "🐟" },
  { id: "slurpfish", name: "Slurpfish", payoutMultiplier: 20, probability: 0.001, symbol: "🎣" },
  { id: "chug_jugs", name: "Chug Jugs", payoutMultiplier: 30, probability: 0.0001, symbol: "🏺" },
  { id: "mythic_mushroom", name: "Mythic Mushroom", payoutMultiplier: 100, probability: 0.00001, symbol: "🍄" },
  { id: "no_match", name: "No Match", payoutMultiplier: 0, probability: 0.66289, symbol: "❌" }
];

function computeSlotBaseEv(symbols) {
  return symbols.reduce((sum, symbol) => {
    const probability = Number(symbol.probability);
    const multiplier = Number(symbol.payoutMultiplier);
    if (!Number.isFinite(probability) || probability <= 0) {
      return sum;
    }
    if (!Number.isFinite(multiplier) || multiplier <= 0) {
      return sum;
    }
    return sum + (probability * multiplier);
  }, 0);
}

export const SLOT_BASE_EV = computeSlotBaseEv(SLOT_SYMBOL_TABLE);
export const SLOT_RTP_SCALE = SLOT_BASE_EV > 0
  ? CASINO_CONFIG.slots.rtpTarget / SLOT_BASE_EV
  : 1;

export const SLOT_SYMBOLS = SLOT_SYMBOL_TABLE.map((symbol) => {
  const effectivePayoutMultiplier = symbol.payoutMultiplier > 0
    ? symbol.payoutMultiplier * SLOT_RTP_SCALE
    : 0;

  return {
    ...symbol,
    effectivePayoutMultiplier
  };
});

export const SLOT_SYMBOLS_BY_ID = SLOT_SYMBOLS.reduce((acc, symbol) => {
  acc[symbol.id] = symbol;
  return acc;
}, {});

export const CHEST_COST_VB = 120;

export const RARITIES = [
  { id: "common", name: "Common", color: "#9ca3af", rank: 1 },
  { id: "uncommon", name: "Uncommon", color: "#22c55e", rank: 2 },
  { id: "rare", name: "Rare", color: "#3b82f6", rank: 3 },
  { id: "epic", name: "Epic", color: "#a855f7", rank: 4 },
  { id: "legendary", name: "Legendary", color: "#f59e0b", rank: 5 },
  { id: "mythic", name: "Mythic", color: "#facc15", rank: 6 }
];

export const RARITY_ORDER = RARITIES.reduce((acc, rarity) => {
  acc[rarity.id] = rarity.rank;
  return acc;
}, {});

function normalizeDistribution(distribution) {
  const entries = Object.entries(distribution)
    .map(([rarity, weight]) => [rarity, Number(weight)])
    .filter(([, weight]) => Number.isFinite(weight) && weight > 0);

  const total = entries.reduce((sum, [, weight]) => sum + weight, 0);
  if (total <= 0) {
    return {};
  }

  const normalized = {};
  let running = 0;

  for (let index = 0; index < entries.length; index += 1) {
    const [rarity, weight] = entries[index];
    if (index === entries.length - 1) {
      normalized[rarity] = Number(Math.max(0, 1 - running).toFixed(6));
    } else {
      const value = Number((weight / total).toFixed(6));
      normalized[rarity] = value;
      running += value;
    }
  }

  return normalized;
}

// Source: FN CC Game Layout PDF, extracted lines 546-553, 557, 920-924.
// Prestige distribution is derived from Full FNCC Stats (Celestial I section) by
// summing rarity bucket rows and normalizing to 1.0 for a single prestige chest roll.
export const CHEST_RARITY_DISTRIBUTIONS = {
  standard: normalizeDistribution({
    common: 0.65,
    uncommon: 0.25,
    rare: 0.1
  }),
  rare: normalizeDistribution({
    rare: 0.7,
    epic: 0.25,
    legendary: 0.05
  }),
  freezer: normalizeDistribution({
    common: 0.85,
    uncommon: 0.15
  }),
  henchmen: normalizeDistribution({
    uncommon: 0.681,
    rare: 0.186,
    epic: 0.088,
    legendary: 0.038,
    mythic: 0.007
  }),
  block: normalizeDistribution({
    epic: 0.86,
    legendary: 0.12,
    mythic: 0.02
  }),
  prestige: normalizeDistribution({
    rare: 0.444,
    epic: 0.252,
    legendary: 0.214,
    mythic: 0.09
  })
};

export const CHEST_CATALOG = [
  {
    id: "standard",
    name: "Standard Chest",
    description: "Balanced chest with common to rare drops.",
    basePriceVB: 500,
    cooldownSeconds: 30,
    rarityPool: ["common", "uncommon", "rare"],
    imagePath: "assets/chests/standard-chest.png"
  },
  {
    id: "rare",
    name: "Rare Chest",
    description: "High-end chest focused on rare to legendary rewards.",
    basePriceVB: 1200,
    cooldownSeconds: 60,
    rarityPool: ["rare", "epic", "legendary"],
    imagePath: "assets/chests/rare-chest.png"
  },
  {
    id: "freezer",
    name: "Freezer Chest",
    description: "Fast-cooldown chest focused on common and uncommon drops.",
    basePriceVB: 350,
    cooldownSeconds: 15,
    rarityPool: ["common", "uncommon"],
    imagePath: "assets/chests/freezer.png"
  },
  {
    id: "henchmen",
    name: "Henchmen Chest",
    description: "Security-grade chest spanning uncommon through mythic.",
    basePriceVB: 2400,
    cooldownSeconds: 300,
    rarityPool: ["uncommon", "rare", "epic", "legendary", "mythic"],
    imagePath: "assets/chests/henchmen-chest.png"
  },
  {
    id: "block",
    name: "Block Chest",
    description: "Late-game chest with epic+ rarity rates.",
    basePriceVB: 5000,
    cooldownSeconds: 600,
    rarityPool: ["epic", "legendary", "mythic"],
    imagePath: "assets/chests/block-chest.png"
  },
  {
    id: "prestige",
    name: "Prestige Chest",
    description: "Prestige-tier chest with strongly boosted top-tier rates.",
    basePriceVB: 12000,
    cooldownSeconds: 900,
    rarityPool: ["rare", "epic", "legendary", "mythic"],
    imagePath: "assets/chests/prestige-chest.png"
  }
];

export const CHEST_IDS = CHEST_CATALOG.map((chest) => chest.id);

export function createOwnedChestsDefaults() {
  const owned = {};
  for (const chestId of CHEST_IDS) {
    owned[chestId] = 0;
  }
  return owned;
}

export function createChestCooldownDefaults() {
  const cooldowns = {};
  for (const chestId of CHEST_IDS) {
    cooldowns[chestId] = 0;
  }
  return cooldowns;
}

// Source: Full FNCC Stats PDF ("Order Of Hidden Rarity / Highest Value" +
// repeated "Hidden Rank / Weight" rows inside chest tables).
export const WEAPON_HIDDEN_RANK = {
  "heavy-sniper-rifle": 1,
  "suppressed-submachine-gun": 2,
  "hunting-rifle": 3,
  "assault-rifle": 4,
  "mini-gun": 5,
  "compact-smg": 6,
  "heavy-shotgun": 7,
  "bolt-action-sniper-rifle": 8,
  "rocket-launcher": 9,
  "hand-cannon": 10,
  "suppressed-sniper-rifle": 11,
  "pump-shotgun": 12,
  "grenade-launcher": 13,
  "tactical-shotgun": 14,
  "semi-auto-sniper-rifle": 15,
  "submachine-gun": 16,
  "suppressed-pistol": 17,
  "burst-assault-rifle": 18,
  "light-machine-gun": 19,
  revolver: 20,
  "scoped-assault-rifle": 21,
  pistol: 22,
  "burst-smg": 23
};

export function hiddenRankToWeight(rank) {
  const safeRank = Number(rank);
  if (!Number.isFinite(safeRank)) {
    return 0;
  }
  return Math.max(1, 24 - Math.floor(safeRank));
}

// Source: Full FNCC Stats PDF weapon value matrix (page 1 extraction).
export const WEAPON_BASE_VALUES = {
  "assault-rifle": {
    common: 6.75,
    uncommon: 9.13,
    rare: 13.6,
    epic: 22.64,
    legendary: 43.88,
    mythic: 163.47
  },
  "pump-shotgun": {
    common: 4.53,
    uncommon: 8.27,
    rare: 10.67,
    epic: 19.54,
    legendary: 39.66
  },
  "tactical-shotgun": {
    common: 3.65,
    uncommon: 6.72,
    rare: 9.88,
    epic: 16.43,
    legendary: 37.83
  },
  "burst-assault-rifle": {
    common: 1.12,
    uncommon: 2.98,
    rare: 5.67,
    epic: 9.66,
    legendary: 26.79
  },
  "scoped-assault-rifle": {
    common: 0.98,
    uncommon: 1.55,
    rare: 3.47,
    epic: 7.89,
    legendary: 18.99
  },
  "heavy-shotgun": {
    common: 7.21,
    uncommon: 11.78,
    rare: 17.55,
    epic: 32.83,
    legendary: 54.92
  },
  "submachine-gun": {
    common: 4.11,
    uncommon: 8.76,
    rare: 11.73,
    epic: 17.88,
    legendary: 34.66
  },
  "suppressed-submachine-gun": {
    common: 7.86,
    uncommon: 17.66,
    rare: 33.98,
    epic: 65.65,
    legendary: 99.65,
    mythic: 347.65
  },
  "burst-smg": {
    common: 4.75,
    uncommon: 10.53,
    rare: 15.44
  },
  pistol: {
    common: 0.86,
    uncommon: 1.88,
    rare: 3.76,
    epic: 7.93,
    legendary: 16.88
  },
  "suppressed-pistol": {
    common: 1.45,
    uncommon: 3.88,
    rare: 7.23,
    epic: 16.77,
    legendary: 29.43
  },
  "compact-smg": {
    epic: 28.94,
    legendary: 62.33
  },
  revolver: {
    common: 1.33,
    uncommon: 2.83,
    rare: 6.43,
    epic: 12.23,
    legendary: 25.31
  },
  "hunting-rifle": {
    uncommon: 8.93,
    rare: 18.54,
    epic: 38.55,
    legendary: 82.34,
    mythic: 244.49
  },
  "bolt-action-sniper-rifle": {
    common: 1.76,
    uncommon: 6.33,
    rare: 12.66,
    epic: 27.88,
    legendary: 53.18
  },
  "heavy-sniper-rifle": {
    rare: 19.55,
    epic: 46.32,
    legendary: 107.43,
    mythic: 513.71
  },
  "semi-auto-sniper-rifle": {
    uncommon: 3.99,
    rare: 9.47,
    epic: 18.11,
    legendary: 36.54
  },
  "suppressed-sniper-rifle": {
    rare: 11.24,
    epic: 23.16,
    legendary: 42.33
  },
  "rocket-launcher": {
    common: 2.89,
    uncommon: 6.55,
    rare: 13.32,
    epic: 24.23,
    legendary: 48.97
  },
  "grenade-launcher": {
    rare: 10.55,
    epic: 20.78,
    legendary: 39.76
  },
  "light-machine-gun": {
    rare: 13.87,
    epic: 27.77
  },
  "mini-gun": {
    rare: 17.94,
    epic: 37.21,
    legendary: 84.23
  },
  "hand-cannon": {
    rare: 12.43,
    epic: 25.45,
    legendary: 42.37
  }
};

const WEAPON_DEFINITIONS = [
  { id: "assault-rifle", name: "Assault Rifle", iconPath: "assets/ui/v-buck-image.png" },
  { id: "pump-shotgun", name: "Pump Shotgun", iconPath: "assets/ui/v-buck-image.png" },
  { id: "tactical-shotgun", name: "Tactical Shotgun", iconPath: "assets/weapons/tactical-shotgun.png" },
  { id: "burst-assault-rifle", name: "Burst Assault Rifle", iconPath: "assets/weapons/burst-assault-rifle.png" },
  { id: "scoped-assault-rifle", name: "Scoped Assault Rifle", iconPath: "assets/ui/v-buck-image.png" },
  { id: "heavy-shotgun", name: "Heavy Shotgun", iconPath: "assets/weapons/heavy_shotgun.png" },
  { id: "submachine-gun", name: "Submachine Gun", iconPath: "assets/ui/v-buck-image.png" },
  { id: "suppressed-submachine-gun", name: "Suppressed Submachine Gun", iconPath: "assets/ui/v-buck-image.png" },
  { id: "burst-smg", name: "Burst SMG", iconPath: "assets/ui/v-buck-image.png" },
  { id: "pistol", name: "Pistol", iconPath: "assets/weapons/pistol.png" },
  { id: "suppressed-pistol", name: "Suppressed Pistol", iconPath: "assets/ui/v-buck-image.png" },
  { id: "compact-smg", name: "Compact SMG", iconPath: "assets/ui/v-buck-image.png" },
  { id: "revolver", name: "Revolver", iconPath: "assets/ui/v-buck-image.png" },
  { id: "hunting-rifle", name: "Hunting Rifle", iconPath: "assets/ui/v-buck-image.png" },
  { id: "bolt-action-sniper-rifle", name: "Bolt-Action Sniper Rifle", iconPath: "assets/weapons/bolt-action-sniper-rifle.png" },
  { id: "heavy-sniper-rifle", name: "Heavy Sniper Rifle", iconPath: "assets/ui/v-buck-image.png" },
  { id: "semi-auto-sniper-rifle", name: "Semi-Auto Sniper Rifle", iconPath: "assets/ui/v-buck-image.png" },
  { id: "suppressed-sniper-rifle", name: "Suppressed Sniper Rifle", iconPath: "assets/ui/v-buck-image.png" },
  { id: "rocket-launcher", name: "Rocket Launcher", iconPath: "assets/weapons/rocket-launcher.png" },
  { id: "grenade-launcher", name: "Grenade Launcher", iconPath: "assets/ui/v-buck-image.png" },
  { id: "light-machine-gun", name: "Light Machine Gun", iconPath: "assets/ui/v-buck-image.png" },
  { id: "mini-gun", name: "Mini Gun", iconPath: "assets/ui/v-buck-image.png" },
  { id: "hand-cannon", name: "Hand Cannon", iconPath: "assets/ui/v-buck-image.png" }
];

function getAllowedRarities(weaponId) {
  const table = WEAPON_BASE_VALUES[weaponId] ?? {};
  return Object.entries(table)
    .filter(([, value]) => Number.isFinite(value) && value >= 0)
    .map(([rarity]) => rarity)
    .sort((a, b) => (RARITY_ORDER[a] ?? 0) - (RARITY_ORDER[b] ?? 0));
}

export const WEAPON_CATALOG = WEAPON_DEFINITIONS.map((definition) => ({
  ...definition,
  hiddenRank: WEAPON_HIDDEN_RANK[definition.id],
  allowedRarities: getAllowedRarities(definition.id)
}));

export const WEAPON_IDS = WEAPON_CATALOG.map((weapon) => weapon.id);

export const WEAPON_BY_ID = WEAPON_CATALOG.reduce((acc, weapon) => {
  acc[weapon.id] = weapon;
  return acc;
}, {});

export const WEAPON_WEIGHTS_BY_RARITY = RARITIES.reduce((acc, rarityMeta) => {
  const rarity = rarityMeta.id;
  const weights = WEAPON_CATALOG
    .filter((weapon) => weapon.allowedRarities.includes(rarity))
    .map((weapon) => ({
      weaponId: weapon.id,
      weight: hiddenRankToWeight(weapon.hiddenRank)
    }))
    .filter((entry) => entry.weight > 0)
    .sort((a, b) => b.weight - a.weight);

  acc[rarity] = weights;
  return acc;
}, {});

export const SHOP_ITEMS = [
  {
    id: "click-drill",
    name: "Click Drill",
    description: "Increases V-Bucks per click.",
    currency: "vb",
    baseCost: 45,
    scaling: 1.34,
    maxLevel: 50,
    effect: {
      type: "rate",
      target: "vbPerClick",
      amount: 0.5
    }
  },
  {
    id: "idle-miner",
    name: "Idle Miner",
    description: "Increases passive V-Bucks per second.",
    currency: "vb",
    baseCost: 110,
    scaling: 1.4,
    maxLevel: 80,
    effect: {
      type: "rate",
      target: "vbPerSecond",
      amount: 0.45
    }
  },
  {
    id: "chip-crate",
    name: "Chip Crate",
    description: "Directly grants casino chips.",
    currency: "vb",
    baseCost: 90,
    scaling: 1.24,
    maxLevel: 40,
    effect: {
      type: "chips",
      amount: 140
    }
  },
  {
    id: "loot-appraiser",
    name: "Loot Appraiser",
    description: "Improves chest resale values.",
    currency: "vb",
    baseCost: 280,
    scaling: 1.55,
    maxLevel: 25,
    effect: {
      type: "chestValueMultiplier",
      amount: 0.06
    }
  }
];

export const BASE_VB_PER_CLICK = 0.5;
export const BASE_CASINO_MAX_BET = CASINO_CONFIG.baseMaxBet;

export const UPGRADE_CATEGORY_META = [
  { id: "money_per_click", label: "Money per Click", sortIndex: 1 },
  { id: "shop_discount", label: "Shop Discount", sortIndex: 2 },
  { id: "offline_income", label: "Offline Income", sortIndex: 3 },
  { id: "max_bet", label: "Max Bet", sortIndex: 4 },
  { id: "xp_boost", label: "XP Boosts", sortIndex: 5 },
  { id: "prestige", label: "Prestige", sortIndex: 6 }
];

export const UPGRADE_CATEGORIES = UPGRADE_CATEGORY_META.map((entry) => entry.id);

const ICONS = {
  money_per_click: "assets/ui/v-buck-image.png",
  shop_discount: "assets/upgrades/shop-discount_upgrade.png",
  offline_income: "assets/upgrades/vbucks-per-sec_upgrade.png",
  max_bet: "assets/upgrades/max-casino-bet_upgrade.png",
  xp_boost: "assets/upgrades/xp-upgrade.png",
  prestige: "assets/chests/prestige-chest.png"
};

const CLICK_UPGRADE_ROWS = [
  ["auto-clicker-i", "Auto Clicker I", 0.3, 100, 1],
  ["auto-clicker-ii", "Auto Clicker II", 0.5, 250, 3],
  ["auto-clicker-iii", "Auto Clicker III", 0.8, 500, 5],
  ["auto-clicker-iv", "Auto Clicker IV", 1.1, 700, 7],
  ["super-tap-v1", "Super Tap v1", 1.5, 1500, 9],
  ["super-tap-v2", "Super Tap v2", 2.0, 2300, 12],
  ["super-tap-v3", "Super Tap v3", 2.2, 3400, 15],
  ["vb-miner-mk-i", "VB Miner MK I", 4.5, 4700, 18],
  ["vb-miner-mk-ii", "VB Miner MK II", 6.7, 10200, 21],
  ["spitter-clicker-1", "Spitter Clicker 1", 10.7, 16700, 25],
  ["spitter-clicker-2", "Spitter Clicker 2.0", 12.3, 19400, 29],
  ["spitter-clicker-3", "Spitter Clicker 3.0 Super", 17.8, 22300, 33],
  ["spitter-clicker-4", "Spitter Clicker 4.0 MAX", 24.6, 29300, 36],
  ["god-clicks", "GOD Clicks", 40.0, 45000, 39]
];

const DISCOUNT_UPGRADE_ROWS = [
  ["coupon-i", "Coupon I", 0.005, 50, 1],
  ["coupon-ii", "Coupon II", 0.0075, 150, 1],
  ["coupon-iii", "Coupon III", 0.01, 350, 1],
  ["retail-v1", "Retail v1", 0.0075, 550, 3],
  ["retail-v2", "Retail v2", 0.015, 800, 3],
  ["bargain-i", "Bargain I", 0.01, 1300, 10],
  ["bargain-ii", "Bargain II", 0.0125, 1800, 10],
  ["bargain-iii", "Bargain III", 0.0175, 2500, 10],
  ["bargain-iv", "Bargain IV", 0.025, 3500, 10],
  ["bargain-v", "Bargain V", 0.035, 5000, 10],
  ["monopoly", "Monopoly", 0.03, 7000, 25],
  ["monopoly-2", "Monopoly 2.0", 0.05, 10000, 25],
  ["monopoly-3", "Monopoly 3.0", 0.07, 15000, 25],
  ["deflation", "Deflation", 0.05, 25000, 35]
];

const OFFLINE_UPGRADE_ROWS = [
  ["ascension-i", "Ascension I", 0.01035, 100, 1],
  ["ascension-ii", "Ascension II", 0.0108, 200, 3],
  ["ascension-iii", "Ascension III", 0.011, 300, 4],
  ["dmg-amp-1", "DMG AMP 1", 0.0118, 500, 6],
  ["dmg-amp-2", "DMG AMP 2.0", 0.0131, 750, 8],
  ["dmg-amp-25", "DMG AMP 2.5", 0.0158, 1000, 10],
  ["dmg-amp-3", "DMG AMP 3.0", 0.0196, 1300, 13],
  ["hyper-efficiency-v1", "Hyper Efficiency v1", 0.0207, 2000, 16],
  ["hyper-efficiency-v2", "Hyper Efficiency v2", 0.0289, 3000, 19],
  ["hyper-efficiency-v3", "Hyper Efficiency v3", 0.0405, 4500, 22],
  ["legend", "Legend", 0.0512, 7000, 25],
  ["legend-mk-ii", "Legend MK II", 0.0557, 10000, 28],
  ["legend-mk-iii", "Legend MK III", 0.0689, 15000, 31],
  ["power-calibration", "Power Calibration", 0.1, 25000, 35]
];

const MAX_BET_UPGRADE_ROWS = [
  ["all-in-i", "All-In I", 50, 1],
  ["all-in-ii", "All-In II", 125, 3],
  ["all-in-iii", "All-In III", 275, 5],
  ["all-in-iv", "All-In IV", 450, 7],
  ["unlimited-v1", "Unlimited v1", 775, 10],
  ["unlimited-v2", "Unlimited v2", 950, 12],
  ["unlimited-v3", "Unlimited v3", 1050, 15],
  ["unlimited-v4", "Unlimited v4", 1345, 17],
  ["jackpot-mk-i", "Jackpot MK I", 1760, 20],
  ["jackpot-mk-ii", "Jackpot MK II", 2340, 24],
  ["jackpot-mk-iii", "Jackpot MK III", 3800, 28],
  ["fortune", "Fortune", 5460, 32],
  ["fortune-2", "Fortune 2.0", 9520, 36],
  ["platinum", "Platinum", 15000, 39]
];

const XP_UPGRADE_ROWS = [
  ["xp-boost-i", "XP Boost I", 2, 75, 1],
  ["xp-boost-ii", "XP Boost II", 2, 150, 2],
  ["xp-boost-iii", "XP Boost III", 1.85, 225, 3],
  ["overdrive-v1", "Overdrive v1", 1.7297297297, 300, 5],
  ["overdrive-v2", "Overdrive v2", 1.65625, 400, 8],
  ["wisdom-x1", "Wisdom X1", 1.7358490566, 800, 12],
  ["wisdom-x2", "Wisdom X2", 1.75, 1200, 15],
  ["wisdom-x3", "Wisdom X3", 1.8664596273, 1600, 18],
  ["wisdom-x4", "Wisdom X4", 1.925124792, 2000, 22],
  ["veteran-mk-i", "Veteran MK I", 1.7882454624, 7000, 29],
  ["veteran-mk-ii", "Veteran MK II", 1.8396135266, 12000, 30],
  ["mastery", "Mastery", 1.9301470588, 22000, 32],
  ["mastery-2", "Mastery 2.0", 1.8340136054, 32000, 33],
  ["ascendant-xp", "Ascendant", 2.1126112764, 50000, 35]
];

const PRESTIGE_UPGRADE_ROWS = [
  ["ascendant-i", "Ascendant I", 175, 10, 0.8, 1.03, 0.01],
  ["ascendant-ii", "Ascendant II", 300, 14, 1.1, 1.035, 0.012],
  ["ascendant-iii", "Ascendant III", 600, 18, 1.5, 1.04, 0.014],
  ["ascendant-iv", "Ascendant IV", 1000, 22, 2.0, 1.045, 0.016],
  ["omega-i", "Omega I", 1500, 26, 2.6, 1.05, 0.018],
  ["omega-ii", "Omega II", 2500, 30, 3.3, 1.055, 0.02],
  ["omega-iii", "Omega III", 6000, 34, 4.1, 1.06, 0.022],
  ["omega-iv", "Omega IV", 8500, 38, 5.0, 1.065, 0.024],
  ["nova-i", "Nova I", 13000, 42, 6.0, 1.07, 0.026],
  ["nova-ii", "Nova II", 20000, 48, 7.2, 1.075, 0.028],
  ["nova-iii", "Nova III", 30000, 54, 8.7, 1.08, 0.03],
  ["nova-iv", "Nova IV", 60000, 60, 10.5, 1.085, 0.032],
  ["celestial-i", "Celestial I", 123000, 66, 12.5, 1.09, 0.035],
  ["celestial-ii", "Celestial II", 200000, 72, 15.0, 1.095, 0.038],
  ["celestial-iii", "Celestial III", 500000, 78, 18.0, 1.1, 0.042],
  ["the-last-ascension", "The Last Ascension", 1000000, 85, 24.0, 1.12, 0.05]
];

function mapUpgradeRows(rows, category, sortStart, mapper) {
  return rows.map((row, index) => mapper(row, category, sortStart + index));
}

const MONEY_PER_CLICK_UPGRADES = mapUpgradeRows(CLICK_UPGRADE_ROWS, "money_per_click", 101, ([id, name, amount, costVB, requiredLevel], category, sortIndex) => ({
  id,
  name,
  category,
  description: `Adds +${amount} VB per click.`,
  iconPath: ICONS.money_per_click,
  costVB,
  requiredLevel,
  maxLevel: 1,
  sortIndex,
  effect: { type: "add_vb_per_click", amount }
}));

const SHOP_DISCOUNT_UPGRADES = mapUpgradeRows(DISCOUNT_UPGRADE_ROWS, "shop_discount", 201, ([id, name, pct, costVB, requiredLevel], category, sortIndex) => ({
  id,
  name,
  category,
  description: `${(pct * 100).toFixed(3).replace(/0+$/, "").replace(/\.$/, "")}% multiplicative chest price reduction.`,
  iconPath: ICONS.shop_discount,
  costVB,
  requiredLevel,
  maxLevel: 1,
  sortIndex,
  effect: { type: "discount_pct", pct }
}));

const OFFLINE_INCOME_UPGRADES = mapUpgradeRows(OFFLINE_UPGRADE_ROWS, "offline_income", 301, ([id, name, pct, costVB, requiredLevel], category, sortIndex) => ({
  id,
  name,
  category,
  description: `${(pct * 100).toFixed(3).replace(/0+$/, "").replace(/\.$/, "")}% multiplicative offline income bonus.`,
  iconPath: ICONS.offline_income,
  costVB,
  requiredLevel,
  maxLevel: 1,
  sortIndex,
  effect: { type: "offline_bonus_pct", pct }
}));

const MAX_BET_UPGRADES = mapUpgradeRows(MAX_BET_UPGRADE_ROWS, "max_bet", 401, ([id, name, costVB, requiredLevel], category, sortIndex) => ({
  id,
  name,
  category,
  description: "Doubles casino max bet.",
  iconPath: ICONS.max_bet,
  costVB,
  requiredLevel,
  maxLevel: 1,
  sortIndex,
  effect: { type: "max_bet_multiplier", mult: 2 }
}));

const XP_BOOST_UPGRADES = mapUpgradeRows(XP_UPGRADE_ROWS, "xp_boost", 501, ([id, name, mult, costVB, requiredLevel], category, sortIndex) => ({
  id,
  name,
  category,
  description: `Multiplies XP gains by x${mult.toFixed(3)}.`,
  iconPath: ICONS.xp_boost,
  costVB,
  requiredLevel,
  maxLevel: 1,
  sortIndex,
  effect: { type: "xp_multiplier", mult }
}));

const PRESTIGE_UPGRADES = mapUpgradeRows(PRESTIGE_UPGRADE_ROWS, "prestige", 601, ([id, name, costVB, requiredLevel, clickAdd, xpMult, offlineBonusPct], category, sortIndex) => ({
  id,
  name,
  category,
  description: "Prestige-only permanent economy boosts.",
  iconPath: ICONS.prestige,
  costVB,
  requiredLevel,
  maxLevel: 1,
  sortIndex,
  effect: {
    type: "prestige_bonus",
    clickAdd,
    xpMult,
    offlineBonusPct
  }
}));

export const UPGRADE_CATALOG = [
  ...MONEY_PER_CLICK_UPGRADES,
  ...SHOP_DISCOUNT_UPGRADES,
  ...OFFLINE_INCOME_UPGRADES,
  ...MAX_BET_UPGRADES,
  ...XP_BOOST_UPGRADES,
  ...PRESTIGE_UPGRADES
];

export const UPGRADE_BY_ID = UPGRADE_CATALOG.reduce((acc, upgrade) => {
  acc[upgrade.id] = upgrade;
  return acc;
}, {});

export function createUpgradeOwnedDefaults() {
  const owned = {};
  for (const upgrade of UPGRADE_CATALOG) {
    owned[upgrade.id] = 0;
  }
  return owned;
}

export function createUpgradeTotalsDefaults() {
  return {
    clickAdd: 0,
    discountMult: 1,
    offlineMult: OFFLINE_MULTIPLIER_BASE,
    xpMult: 1,
    maxBet: BASE_CASINO_MAX_BET
  };
}

// Compatibility alias used by existing modules.
export const UPGRADE_ITEMS = UPGRADE_CATALOG;

export const CHIP_PACKS = [
  {
    id: "small",
    name: "Small Chip Pack",
    vbCost: 35,
    chips: 85
  },
  {
    id: "medium",
    name: "Medium Chip Pack",
    vbCost: 150,
    chips: 420
  },
  {
    id: "large",
    name: "Large Chip Pack",
    vbCost: 520,
    chips: 1700
  }
];

export const SLOT_OUTCOMES = [
  {
    label: "Bust",
    multiplier: 0,
    weight: 42
  },
  {
    label: "Break Even",
    multiplier: 1,
    weight: 28
  },
  {
    label: "Double",
    multiplier: 2,
    weight: 20
  },
  {
    label: "Jackpot",
    multiplier: 5,
    weight: 10
  }
];

function progressFromPath(state, path) {
  const value = path.split(".").reduce((node, key) => (node ? node[key] : 0), state);
  const number = Number(value);
  if (!Number.isFinite(number)) {
    return 0;
  }
  return Math.max(0, number);
}

export const ACHIEVEMENT_CATALOG = [
  {
    id: "chest_master_100",
    name: "Chest Master",
    description: "Open 100 chests.",
    category: "chests",
    target: 100,
    progressFn: (state) => progressFromPath(state, "stats.totalChestsOpened"),
    reward: {
      vb: 15000,
      chips: 2500,
      bonus: [{ type: "click_mult", mult: 1.01 }]
    }
  },
  {
    id: "coinflip_winner_10",
    name: "Coinflip Contender",
    description: "Win 10 coinflips.",
    category: "casino",
    target: 10,
    progressFn: (state) => progressFromPath(state, "stats.casino.coinflipWins"),
    reward: {
      vb: 0,
      chips: 8000,
      bonus: [{ type: "xp_mult", mult: 1.02 }]
    }
  },
  {
    id: "wealth_1m_vb",
    name: "Millionaire",
    description: "Reach 1,000,000 VB.",
    category: "wealth",
    target: 1_000_000,
    progressFn: (state) => progressFromPath(state, "currencies.vb"),
    reward: {
      vb: 50000,
      chips: 10000,
      bonus: [{ type: "shop_discount_pct", pct: 0.01 }]
    }
  },
  {
    id: "click_starter_500",
    name: "Starter Tapper",
    description: "Make 500 clicks.",
    category: "clicking",
    target: 500,
    progressFn: (state) => progressFromPath(state, "stats.totalClicks"),
    reward: {
      vb: 2500,
      chips: 1000,
      bonus: [{ type: "click_mult", mult: 1.01 }]
    }
  },
  {
    id: "click_legend_5000",
    name: "Tap Legend",
    description: "Make 5,000 clicks.",
    category: "clicking",
    target: 5000,
    progressFn: (state) => progressFromPath(state, "stats.totalClicks"),
    reward: {
      vb: 15000,
      chips: 3500,
      bonus: [{ type: "click_mult", mult: 1.015 }]
    }
  },
  {
    id: "casino_wager_100k",
    name: "Table Volume",
    description: "Wager 100,000 chips in total.",
    category: "casino",
    target: 100_000,
    progressFn: (state) => progressFromPath(state, "stats.totalChipsWagered"),
    reward: {
      vb: 10000,
      chips: 15000,
      bonus: [{ type: "xp_mult", mult: 1.03 }]
    }
  },
  {
    id: "slots_runner_250",
    name: "Slot Runner",
    description: "Play 250 slots spins.",
    category: "casino",
    target: 250,
    progressFn: (state) => progressFromPath(state, "stats.casino.slotsPlays"),
    reward: {
      vb: 0,
      chips: 18000,
      bonus: [{ type: "offline_mult_bonus_pct", pct: 0.03 }]
    }
  },
  {
    id: "jackpot_wins_3",
    name: "Jackpot Taker",
    description: "Win 3 jackpot rounds.",
    category: "casino",
    target: 3,
    progressFn: (state) => progressFromPath(state, "stats.casino.jackpotWins"),
    reward: {
      vb: 30000,
      chips: 25000,
      bonus: [{ type: "vbps_mult", mult: 1.04 }]
    }
  },
  {
    id: "drop_collector_250",
    name: "Drop Collector",
    description: "Receive 250 weapon drops.",
    category: "collection",
    target: 250,
    progressFn: (state) => progressFromPath(state, "stats.totalDrops"),
    reward: {
      vb: 18000,
      chips: 6000,
      bonus: [{ type: "shop_discount_pct", pct: 0.01 }]
    }
  },
  {
    id: "inventory_100",
    name: "Arsenal Builder",
    description: "Hold 100 inventory items.",
    category: "collection",
    target: 100,
    progressFn: (state) => Array.isArray(state?.inventory?.items) ? state.inventory.items.length : 0,
    reward: {
      vb: 10000,
      chips: 10000,
      bonus: [{ type: "vbps_mult", mult: 1.03 }]
    }
  },
  {
    id: "level_40",
    name: "Seasoned",
    description: "Reach level 40.",
    category: "wealth",
    target: 40,
    progressFn: (state) => progressFromPath(state, "xp.level"),
    reward: {
      vb: 35000,
      chips: 8000,
      bonus: [{ type: "xp_mult", mult: 1.03 }]
    }
  },
  {
    id: "level_75",
    name: "Endgame Ready",
    description: "Reach level 75.",
    category: "wealth",
    target: 75,
    progressFn: (state) => progressFromPath(state, "xp.level"),
    reward: {
      vb: 90000,
      chips: 25000,
      bonus: [{ type: "offline_mult_bonus_pct", pct: 0.05 }]
    }
  }
];

export const ACHIEVEMENTS = ACHIEVEMENT_CATALOG;

```

## File: $file
```js
import { VERSION } from "./config.js";
import {
  BASE_VB_PER_CLICK,
  CASINO_CONFIG,
  CASINO_STATS_DEFAULTS,
  CHEST_IDS,
  META_DEFAULTS,
  PRESTIGE_CONFIG,
  RARITY_ORDER,
  SETTINGS_DEFAULTS,
  STATS_DEFAULTS,
  UPGRADE_CATALOG,
  createChestCooldownDefaults,
  createOwnedChestsDefaults,
  createUpgradeOwnedDefaults,
  createUpgradeTotalsDefaults
} from "./data.js";
import {
  INVENTORY_PAGE_SIZE,
  clampPageNumber,
  normalizeInventorySort,
  sanitizeSelectedMap
} from "./inventory.js";
import { ensureAchievementsForState } from "./achievements.js";
import { applyDerivedUpgrades } from "./upgrades.js";
import { computePrestigePointsForLevel, normalizeXpState } from "./xp.js";
import { clamp, createUid, roundXp, safeNumber, toFiniteNumber } from "./utils.js";

function toSafeDate(value, fallback = new Date()) {
  const parsed = value instanceof Date ? value : new Date(value);
  return Number.isNaN(parsed.getTime()) ? fallback : parsed;
}

function deepMerge(target, patch) {
  if (!patch || typeof patch !== "object" || Array.isArray(patch)) {
    return patch;
  }

  const base = target && typeof target === "object" && !Array.isArray(target) ? target : {};
  const merged = { ...base };

  for (const [key, value] of Object.entries(patch)) {
    if (value && typeof value === "object" && !Array.isArray(value)) {
      merged[key] = deepMerge(base[key], value);
    } else {
      merged[key] = value;
    }
  }

  return merged;
}

function setByPath(target, path, value) {
  const parts = String(path).split(".").filter(Boolean);
  if (parts.length === 0) {
    return;
  }

  let cursor = target;
  for (let i = 0; i < parts.length - 1; i += 1) {
    const key = parts[i];
    if (!cursor[key] || typeof cursor[key] !== "object" || Array.isArray(cursor[key])) {
      cursor[key] = {};
    }
    cursor = cursor[key];
  }
  cursor[parts[parts.length - 1]] = value;
}

function sanitizeDiscounts(discounts) {
  if (!Array.isArray(discounts)) {
    return [];
  }

  const normalized = [];
  for (const entry of discounts) {
    if (!entry || typeof entry !== "object") {
      continue;
    }

    const id = String(entry.id ?? "").trim() || `discount-${normalized.length + 1}`;
    const pct = Math.min(0.95, Math.max(0, safeNumber(entry.pct ?? entry.percent, 0)));
    normalized.push({ id, pct });
  }

  return normalized;
}

function sanitizeOwnedChests(ownedChests) {
  const defaults = createOwnedChestsDefaults();
  const next = { ...defaults };

  if (ownedChests && typeof ownedChests === "object" && !Array.isArray(ownedChests)) {
    for (const chestId of CHEST_IDS) {
      next[chestId] = Math.max(0, Math.floor(safeNumber(ownedChests[chestId], 0)));
    }
  }

  return next;
}

function sanitizeShopCooldowns(cooldowns) {
  const normalized = {};
  if (cooldowns && typeof cooldowns === "object" && !Array.isArray(cooldowns)) {
    for (const [key, value] of Object.entries(cooldowns)) {
      normalized[key] = Math.max(0, Math.floor(safeNumber(value, 0)));
    }
  }

  for (const [chestId, defaultValue] of Object.entries(createChestCooldownDefaults())) {
    if (!(chestId in normalized)) {
      normalized[chestId] = defaultValue;
    }
  }

  return normalized;
}

function sanitizeRecentDrops(recentDrops) {
  if (!Array.isArray(recentDrops)) {
    return [];
  }

  return recentDrops
    .filter((entry) => entry && typeof entry === "object")
    .map((entry) => ({
      uid: String(entry.uid ?? createUid("drop")),
      chestId: String(entry.chestId ?? "standard"),
      chestName: String(entry.chestName ?? entry.chestId ?? "Chest"),
      weaponId: String(entry.weaponId ?? "unknown"),
      weaponName: String(entry.weaponName ?? entry.name ?? "Unknown Weapon"),
      rarity: String(entry.rarity ?? "common").toLowerCase(),
      baseValueVB: Math.max(0, safeNumber(entry.baseValueVB ?? entry.value, 0)),
      timestampMs: Math.max(0, Math.floor(safeNumber(entry.timestampMs ?? entry.createdAtMs, Date.now())))
    }))
    .slice(0, 50);
}

function sanitizeCasinoLog(logEntries) {
  if (!Array.isArray(logEntries)) {
    return [];
  }

  return logEntries
    .filter((entry) => entry && typeof entry === "object")
    .map((entry) => ({
      id: String(entry.id ?? createUid("casino-log")),
      game: String(entry.game ?? "casino"),
      bet: Math.max(0, safeNumber(entry.bet, 0)),
      result: String(entry.result ?? "-"),
      deltaChips: safeNumber(entry.deltaChips, 0),
      ts: Math.max(0, Math.floor(safeNumber(entry.ts, Date.now())))
    }))
    .slice(0, 30);
}

function sanitizeCasinoState(casino) {
  const next = casino && typeof casino === "object" && !Array.isArray(casino)
    ? casino
    : {};

  next.maxBet = Math.max(1, Math.floor(safeNumber(next.maxBet, CASINO_CONFIG.baseMaxBet)));

  const coinflip = next.coinflip && typeof next.coinflip === "object" ? next.coinflip : {};
  next.coinflip = {
    lastResult: String(coinflip.lastResult ?? "-"),
    streak: Math.max(0, Math.floor(safeNumber(coinflip.streak, 0))),
    lastBet: Math.max(0, Math.floor(safeNumber(coinflip.lastBet, 0)))
  };

  const slots = next.slots && typeof next.slots === "object" ? next.slots : {};
  next.slots = {
    lastSpin: slots.lastSpin && typeof slots.lastSpin === "object" ? slots.lastSpin : null,
    autoSpinOn: Boolean(slots.autoSpinOn),
    autoSpinUntilStop: Boolean(slots.autoSpinUntilStop),
    spinsRemaining: Math.max(0, Math.floor(safeNumber(slots.spinsRemaining, 0))),
    lastWin: Math.max(0, safeNumber(slots.lastWin, 0)),
    lastSymbol: String(slots.lastSymbol ?? "no_match")
  };

  const jackpot = next.jackpot && typeof next.jackpot === "object" ? next.jackpot : {};
  next.jackpot = {
    currentLobby: jackpot.currentLobby && typeof jackpot.currentLobby === "object" ? jackpot.currentLobby : null,
    lastWinner: String(jackpot.lastWinner ?? "-"),
    lastRound: jackpot.lastRound && typeof jackpot.lastRound === "object" ? jackpot.lastRound : null
  };

  next.log = sanitizeCasinoLog(next.log);
  return next;
}

function sanitizeInventoryAudit(auditLog) {
  if (!Array.isArray(auditLog)) {
    return [];
  }

  return auditLog
    .filter((entry) => entry && typeof entry === "object")
    .map((entry) => ({
      id: String(entry.id ?? createUid("inv-audit")),
      type: String(entry.type ?? "unknown"),
      uid: entry.uid ? String(entry.uid) : "",
      name: entry.name ? String(entry.name) : "",
      gainVB: Math.max(0, safeNumber(entry.gainVB, 0)),
      gainChips: Math.max(0, safeNumber(entry.gainChips, 0)),
      count: Math.max(0, Math.floor(safeNumber(entry.count, 0))),
      totalGainVB: Math.max(0, safeNumber(entry.totalGainVB, 0)),
      ts: Math.max(0, Math.floor(safeNumber(entry.ts, Date.now()))),
      metadata: entry.metadata && typeof entry.metadata === "object" ? entry.metadata : {}
    }))
    .slice(0, 200);
}

function normalizeInventoryItem(item) {
  const rarityKey = String(item?.rarity ?? "common").toLowerCase();
  const rarity = RARITY_ORDER[rarityKey] ? rarityKey : "common";
  const baseValueVB = Math.max(0, safeNumber(item?.baseValueVB ?? item?.value, 0));

  const createdAtMsRaw = item?.createdAtMs ?? new Date(item?.acquiredAt ?? Date.now()).getTime();
  const createdAtMs = Math.max(0, Math.floor(safeNumber(createdAtMsRaw, Date.now())));

  const uid = String(item?.uid ?? createUid("item"));
  const weaponId = String(item?.weaponId ?? "unknown-weapon");
  const name = String(item?.name ?? weaponId);
  const sourceChestId = String(item?.sourceChestId ?? "standard");
  const sold = Boolean(item?.sold);
  const convertedToChips = Boolean(item?.convertedToChips);
  const iconPath = String(item?.iconPath ?? item?.icon ?? "assets/ui/v-buck-image.png");

  return {
    uid,
    weaponId,
    name,
    rarity,
    rarityRank: RARITY_ORDER[rarity] ?? 1,
    baseValueVB,
    createdAtMs,
    sourceChestId,
    sold,
    convertedToChips,
    soldForVB: Math.max(0, safeNumber(item?.soldForVB, 0)),
    convertedChipValue: Math.max(0, safeNumber(item?.convertedChipValue, 0)),
    soldAtMs: Math.max(0, Math.floor(safeNumber(item?.soldAtMs, 0))),
    convertedAtMs: Math.max(0, Math.floor(safeNumber(item?.convertedAtMs, 0))),
    iconPath,
    value: baseValueVB,
    icon: iconPath,
    acquiredAt: new Date(createdAtMs).toISOString()
  };
}

function sanitizeInventoryItems(items) {
  if (!Array.isArray(items)) {
    return [];
  }

  return items
    .filter((item) => item && typeof item === "object")
    .map((item) => normalizeInventoryItem(item));
}

export function createDefaultState() {
  const now = new Date();
  const nowMs = now.getTime();

  return {
    meta: {
      version: VERSION,
      createdAt: now,
      lastSavedAt: now,
      lastSeenAt: now,
      lastTickAt: nowMs,
      pendingOfflineVB: META_DEFAULTS.pendingOfflineVB,
      pendingOfflineSeconds: META_DEFAULTS.pendingOfflineSeconds,
      pendingOfflineMultiplier: META_DEFAULTS.pendingOfflineMultiplier,
      clockWarningShownAt: META_DEFAULTS.clockWarningShownAt,
      playtimeMs: META_DEFAULTS.playtimeMs,
      sessionStartedAt: nowMs
    },
    currencies: {
      vb: 0,
      chips: 0
    },
    rates: {
      vbPerClick: BASE_VB_PER_CLICK,
      baseVbPerSecond: 0,
      vbPerSecond: 0
    },
    xp: {
      xp: 0,
      level: 1,
      totalXpEarned: 0
    },
    settings: {
      sound: true,
      soundVolume: SETTINGS_DEFAULTS.soundVolume,
      animations: true,
      casinoSafety: true,
      autoSellEnabled: false,
      autoSellThreshold: 0,
      autoOpenEnabled: false,
      autoOpenChestId: SETTINGS_DEFAULTS.autoOpenChestId,
      autoOpenIntervalMs: SETTINGS_DEFAULTS.autoOpenIntervalMs,
      showEconomyDebug: SETTINGS_DEFAULTS.showEconomyDebug,
      showDeveloperQA: SETTINGS_DEFAULTS.showDeveloperQA,
      reduceMotion: SETTINGS_DEFAULTS.reduceMotion
    },
    stats: {
      totalClicks: 0,
      totalChestsOpened: 0,
      totalDrops: STATS_DEFAULTS.totalDrops,
      totalVBSpent: 0,
      totalChipsWagered: 0,
      totalOfflineVB: STATS_DEFAULTS.totalOfflineVB,
      totalVBEarnedFromSales: STATS_DEFAULTS.totalVBEarnedFromSales,
      totalChipsFromConversions: STATS_DEFAULTS.totalChipsFromConversions,
      totalXPFromClicks: STATS_DEFAULTS.totalXPFromClicks,
      totalXPFromChests: STATS_DEFAULTS.totalXPFromChests,
      totalXPFromCasino: STATS_DEFAULTS.totalXPFromCasino,
      achievementsClaimedCount: STATS_DEFAULTS.achievementsClaimedCount,
      totalAchievementVB: STATS_DEFAULTS.totalAchievementVB,
      totalAchievementChips: STATS_DEFAULTS.totalAchievementChips,
      casino: {
        coinflipPlays: CASINO_STATS_DEFAULTS.coinflipPlays,
        coinflipWins: CASINO_STATS_DEFAULTS.coinflipWins,
        slotsPlays: CASINO_STATS_DEFAULTS.slotsPlays,
        slotsTotalWon: CASINO_STATS_DEFAULTS.slotsTotalWon,
        jackpotPlays: CASINO_STATS_DEFAULTS.jackpotPlays,
        jackpotWins: CASINO_STATS_DEFAULTS.jackpotWins
      }
    },
    inventory: {
      items: [],
      page: 1,
      pageSize: INVENTORY_PAGE_SIZE,
      sort: "rarity",
      ascending: true,
      selected: {},
      multiSelectEnabled: false,
      ownedChests: createOwnedChestsDefaults(),
      openQueue: [],
      recentDrops: [],
      auditLog: []
    },
    shop: {
      discounts: [],
      cooldowns: createChestCooldownDefaults()
    },
    achievements: {
      claimed: {},
      lastClaimedAt: {},
      bonuses: {
        clickMult: 1,
        vbpsMult: 1,
        discountMult: 1,
        xpMult: 1,
        offlineMult: 1
      }
    },
    upgrades: {
      owned: createUpgradeOwnedDefaults(),
      totals: createUpgradeTotalsDefaults()
    },
    casino: {
      maxBet: CASINO_CONFIG.baseMaxBet,
      coinflip: {
        lastResult: "-",
        streak: 0,
        lastBet: 0
      },
      slots: {
        lastSpin: null,
        autoSpinOn: false,
        autoSpinUntilStop: false,
        spinsRemaining: 0,
        lastWin: 0,
        lastSymbol: "no_match"
      },
      jackpot: {
        currentLobby: null,
        lastWinner: "-",
        lastRound: null
      },
      log: []
    },
    prestige: {
      count: 0,
      points: 0,
      xpMultiplier: 1
    }
  };
}

let gameState = createDefaultState();

export function getState() {
  return gameState;
}

export function syncProgression(state) {
  normalizeXpState(state);
}

export function recomputeDerivedTotals(state) {
  ensureAchievementsForState(state);
  applyDerivedUpgrades(state);
  syncProgression(state);
}

export function sanitizeState(state) {
  state.meta.version = VERSION;
  state.meta.createdAt = toSafeDate(state.meta.createdAt);
  state.meta.lastSavedAt = toSafeDate(state.meta.lastSavedAt);
  state.meta.lastSeenAt = toSafeDate(state.meta.lastSeenAt);
  state.meta.lastTickAt = Math.max(0, Math.floor(safeNumber(state.meta.lastTickAt, state.meta.lastSeenAt.getTime())));
  state.meta.pendingOfflineVB = Math.max(0, safeNumber(state.meta.pendingOfflineVB, META_DEFAULTS.pendingOfflineVB));
  state.meta.pendingOfflineSeconds = Math.max(0, safeNumber(
    state.meta.pendingOfflineSeconds,
    META_DEFAULTS.pendingOfflineSeconds
  ));
  state.meta.pendingOfflineMultiplier = Math.min(1, Math.max(0, safeNumber(
    state.meta.pendingOfflineMultiplier,
    META_DEFAULTS.pendingOfflineMultiplier
  )));
  state.meta.clockWarningShownAt = Math.max(0, Math.floor(safeNumber(
    state.meta.clockWarningShownAt,
    META_DEFAULTS.clockWarningShownAt
  )));
  state.meta.playtimeMs = Math.max(0, Math.floor(safeNumber(
    state.meta.playtimeMs,
    META_DEFAULTS.playtimeMs
  )));
  state.meta.sessionStartedAt = Math.max(0, Math.floor(safeNumber(
    state.meta.sessionStartedAt,
    Date.now()
  )));

  state.currencies.vb = Math.max(0, safeNumber(state.currencies.vb, 0));
  state.currencies.chips = Math.max(0, safeNumber(state.currencies.chips, 0));

  state.rates.vbPerClick = Math.max(0, safeNumber(state.rates.vbPerClick, 0));
  state.rates.baseVbPerSecond = Math.max(
    0,
    safeNumber(state.rates.baseVbPerSecond, state.rates.vbPerSecond)
  );
  state.rates.vbPerSecond = Math.max(0, safeNumber(state.rates.vbPerSecond, 0));

  state.xp.level = Math.max(1, Math.floor(safeNumber(state.xp.level, 1)));
  state.xp.xp = Math.max(0, roundXp(safeNumber(state.xp.xp, 0)));
  state.xp.totalXpEarned = Math.max(0, roundXp(safeNumber(state.xp.totalXpEarned, 0)));

  state.settings.sound = Boolean(state.settings.sound);
  state.settings.soundVolume = clamp(safeNumber(state.settings.soundVolume, SETTINGS_DEFAULTS.soundVolume), 0, 1);
  state.settings.animations = Boolean(state.settings.animations);
  state.settings.casinoSafety = Boolean(state.settings.casinoSafety);
  state.settings.autoSellEnabled = Boolean(state.settings.autoSellEnabled);
  state.settings.autoOpenEnabled = Boolean(state.settings.autoOpenEnabled);
  const safeAutoOpenChestId = String(state.settings.autoOpenChestId ?? SETTINGS_DEFAULTS.autoOpenChestId);
  state.settings.autoOpenChestId = CHEST_IDS.includes(safeAutoOpenChestId)
    ? safeAutoOpenChestId
    : SETTINGS_DEFAULTS.autoOpenChestId;
  state.settings.autoOpenIntervalMs = Math.max(200, Math.min(5000, Math.floor(safeNumber(
    state.settings.autoOpenIntervalMs,
    SETTINGS_DEFAULTS.autoOpenIntervalMs
  ))));
  state.settings.showEconomyDebug = Boolean(state.settings.showEconomyDebug);
  state.settings.showDeveloperQA = Boolean(state.settings.showDeveloperQA);
  state.settings.reduceMotion = Boolean(state.settings.reduceMotion);
  if (state.settings.reduceMotion) {
    state.settings.animations = false;
  }
  state.settings.autoSellThreshold = Math.max(0, safeNumber(state.settings.autoSellThreshold, 0));

  state.stats.totalClicks = Math.max(0, Math.floor(safeNumber(state.stats.totalClicks, 0)));
  state.stats.totalChestsOpened = Math.max(0, Math.floor(safeNumber(state.stats.totalChestsOpened, 0)));
  state.stats.totalDrops = Math.max(0, Math.floor(safeNumber(state.stats.totalDrops, STATS_DEFAULTS.totalDrops)));
  state.stats.totalVBSpent = Math.max(0, safeNumber(state.stats.totalVBSpent, 0));
  state.stats.totalChipsWagered = Math.max(0, safeNumber(state.stats.totalChipsWagered, 0));
  state.stats.totalOfflineVB = Math.max(0, safeNumber(state.stats.totalOfflineVB, STATS_DEFAULTS.totalOfflineVB));
  state.stats.totalVBEarnedFromSales = Math.max(0, safeNumber(
    state.stats.totalVBEarnedFromSales,
    STATS_DEFAULTS.totalVBEarnedFromSales
  ));
  state.stats.totalChipsFromConversions = Math.max(0, safeNumber(
    state.stats.totalChipsFromConversions,
    STATS_DEFAULTS.totalChipsFromConversions
  ));
  state.stats.totalXPFromClicks = Math.max(0, roundXp(safeNumber(
    state.stats.totalXPFromClicks,
    STATS_DEFAULTS.totalXPFromClicks
  )));
  state.stats.totalXPFromChests = Math.max(0, roundXp(safeNumber(
    state.stats.totalXPFromChests,
    STATS_DEFAULTS.totalXPFromChests
  )));
  state.stats.totalXPFromCasino = Math.max(0, roundXp(safeNumber(
    state.stats.totalXPFromCasino,
    STATS_DEFAULTS.totalXPFromCasino
  )));
  state.stats.achievementsClaimedCount = Math.max(0, Math.floor(safeNumber(
    state.stats.achievementsClaimedCount,
    STATS_DEFAULTS.achievementsClaimedCount
  )));
  state.stats.totalAchievementVB = Math.max(0, safeNumber(
    state.stats.totalAchievementVB,
    STATS_DEFAULTS.totalAchievementVB
  ));
  state.stats.totalAchievementChips = Math.max(0, safeNumber(
    state.stats.totalAchievementChips,
    STATS_DEFAULTS.totalAchievementChips
  ));
  if (!state.stats.casino || typeof state.stats.casino !== "object" || Array.isArray(state.stats.casino)) {
    state.stats.casino = {};
  }
  state.stats.casino.coinflipPlays = Math.max(0, Math.floor(safeNumber(
    state.stats.casino.coinflipPlays,
    CASINO_STATS_DEFAULTS.coinflipPlays
  )));
  state.stats.casino.coinflipWins = Math.max(0, Math.floor(safeNumber(
    state.stats.casino.coinflipWins,
    CASINO_STATS_DEFAULTS.coinflipWins
  )));
  state.stats.casino.slotsPlays = Math.max(0, Math.floor(safeNumber(
    state.stats.casino.slotsPlays,
    CASINO_STATS_DEFAULTS.slotsPlays
  )));
  state.stats.casino.slotsTotalWon = Math.max(0, safeNumber(
    state.stats.casino.slotsTotalWon,
    CASINO_STATS_DEFAULTS.slotsTotalWon
  ));
  state.stats.casino.jackpotPlays = Math.max(0, Math.floor(safeNumber(
    state.stats.casino.jackpotPlays,
    CASINO_STATS_DEFAULTS.jackpotPlays
  )));
  state.stats.casino.jackpotWins = Math.max(0, Math.floor(safeNumber(
    state.stats.casino.jackpotWins,
    CASINO_STATS_DEFAULTS.jackpotWins
  )));

  state.inventory.items = sanitizeInventoryItems(state.inventory.items);
  state.inventory.pageSize = INVENTORY_PAGE_SIZE;
  state.inventory.sort = normalizeInventorySort(state.inventory.sort);
  state.inventory.ascending = Boolean(state.inventory.ascending);
  state.inventory.selected = sanitizeSelectedMap(state.inventory.selected, state.inventory.items);
  state.inventory.multiSelectEnabled = Boolean(state.inventory.multiSelectEnabled);
  state.inventory.ownedChests = sanitizeOwnedChests(state.inventory.ownedChests);
  if (!Array.isArray(state.inventory.openQueue)) {
    state.inventory.openQueue = [];
  }
  if (state.inventory.openQueue.length > 200) {
    state.inventory.openQueue = state.inventory.openQueue.slice(0, 200);
  }
  state.inventory.recentDrops = sanitizeRecentDrops(state.inventory.recentDrops);
  state.inventory.auditLog = sanitizeInventoryAudit(state.inventory.auditLog);
  state.inventory.page = clampPageNumber(
    state.inventory.page,
    state.inventory.items.length,
    state.inventory.pageSize
  );

  state.shop.discounts = sanitizeDiscounts(state.shop.discounts);
  state.shop.cooldowns = sanitizeShopCooldowns(state.shop.cooldowns);

  state.casino = sanitizeCasinoState(state.casino);

  state.prestige.count = Math.max(0, Math.floor(safeNumber(state.prestige.count, 0)));
  state.prestige.points = Math.max(0, Math.floor(safeNumber(state.prestige.points, 0)));
  state.prestige.xpMultiplier = Math.max(1, safeNumber(state.prestige.xpMultiplier, 1));

  recomputeDerivedTotals(state);
}

export function setState(nextState) {
  gameState = nextState;
  sanitizeState(gameState);
  return gameState;
}

export function updateState(mutator) {
  mutator(gameState);
  sanitizeState(gameState);
  return gameState;
}

export const mutateState = updateState;

export function mergeState(patch) {
  gameState = deepMerge(gameState, patch);
  sanitizeState(gameState);
  return gameState;
}

export function patchState(path, value) {
  setByPath(gameState, path, value);
  sanitizeState(gameState);
  return gameState;
}

export function hydrateState(rawState) {
  const base = createDefaultState();
  if (!rawState || typeof rawState !== "object") {
    sanitizeState(base);
    return base;
  }

  const legacyXpValue = typeof rawState.xp === "number"
    ? rawState.xp
    : rawState.xp?.xp;
  const legacyLevelValue = typeof rawState.level === "number"
    ? rawState.level
    : rawState.xp?.level;
  const legacyTotalXpEarned = rawState.xp?.totalXpEarned ?? rawState.stats?.totalXpEarned;

  const hydrated = {
    meta: {
      version: rawState.meta?.version ?? base.meta.version,
      createdAt: toSafeDate(rawState.meta?.createdAt, base.meta.createdAt),
      lastSavedAt: toSafeDate(rawState.meta?.lastSavedAt, base.meta.lastSavedAt),
      lastSeenAt: toSafeDate(rawState.meta?.lastSeenAt, base.meta.lastSeenAt),
      lastTickAt: rawState.meta?.lastTickAt ?? base.meta.lastTickAt,
      pendingOfflineVB: rawState.meta?.pendingOfflineVB ?? base.meta.pendingOfflineVB,
      pendingOfflineSeconds: rawState.meta?.pendingOfflineSeconds ?? base.meta.pendingOfflineSeconds,
      pendingOfflineMultiplier: rawState.meta?.pendingOfflineMultiplier ?? base.meta.pendingOfflineMultiplier,
      clockWarningShownAt: rawState.meta?.clockWarningShownAt ?? base.meta.clockWarningShownAt,
      playtimeMs: rawState.meta?.playtimeMs ?? base.meta.playtimeMs,
      sessionStartedAt: rawState.meta?.sessionStartedAt ?? base.meta.sessionStartedAt
    },
    currencies: {
      vb: rawState.currencies?.vb ?? base.currencies.vb,
      chips: rawState.currencies?.chips ?? base.currencies.chips
    },
    rates: {
      vbPerClick: rawState.rates?.vbPerClick ?? base.rates.vbPerClick,
      baseVbPerSecond: rawState.rates?.baseVbPerSecond ?? rawState.rates?.vbPerSecond ?? base.rates.baseVbPerSecond,
      vbPerSecond: rawState.rates?.vbPerSecond ?? base.rates.vbPerSecond
    },
    xp: {
      xp: legacyXpValue ?? base.xp.xp,
      level: legacyLevelValue ?? base.xp.level,
      totalXpEarned: legacyTotalXpEarned ?? base.xp.totalXpEarned
    },
    settings: {
      sound: rawState.settings?.sound ?? base.settings.sound,
      soundVolume: rawState.settings?.soundVolume ?? base.settings.soundVolume,
      animations: rawState.settings?.animations ?? base.settings.animations,
      casinoSafety: rawState.settings?.casinoSafety ?? base.settings.casinoSafety,
      autoSellEnabled: rawState.settings?.autoSellEnabled ?? base.settings.autoSellEnabled,
      autoSellThreshold: rawState.settings?.autoSellThreshold ?? base.settings.autoSellThreshold,
      autoOpenEnabled: rawState.settings?.autoOpenEnabled ?? base.settings.autoOpenEnabled,
      autoOpenChestId: rawState.settings?.autoOpenChestId ?? base.settings.autoOpenChestId,
      autoOpenIntervalMs: rawState.settings?.autoOpenIntervalMs ?? base.settings.autoOpenIntervalMs,
      showEconomyDebug: rawState.settings?.showEconomyDebug ?? base.settings.showEconomyDebug,
      showDeveloperQA: rawState.settings?.showDeveloperQA ?? base.settings.showDeveloperQA,
      reduceMotion: rawState.settings?.reduceMotion ?? base.settings.reduceMotion
    },
    stats: {
      totalClicks: rawState.stats?.totalClicks ?? base.stats.totalClicks,
      totalChestsOpened: rawState.stats?.totalChestsOpened ?? base.stats.totalChestsOpened,
      totalDrops: rawState.stats?.totalDrops ?? base.stats.totalDrops,
      totalVBSpent: rawState.stats?.totalVBSpent ?? base.stats.totalVBSpent,
      totalChipsWagered: rawState.stats?.totalChipsWagered ?? base.stats.totalChipsWagered,
      totalOfflineVB: rawState.stats?.totalOfflineVB ?? base.stats.totalOfflineVB,
      totalVBEarnedFromSales: rawState.stats?.totalVBEarnedFromSales ?? base.stats.totalVBEarnedFromSales,
      totalChipsFromConversions: rawState.stats?.totalChipsFromConversions ?? base.stats.totalChipsFromConversions,
      totalXPFromClicks: rawState.stats?.totalXPFromClicks ?? base.stats.totalXPFromClicks,
      totalXPFromChests: rawState.stats?.totalXPFromChests ?? base.stats.totalXPFromChests,
      totalXPFromCasino: rawState.stats?.totalXPFromCasino ?? base.stats.totalXPFromCasino,
      achievementsClaimedCount: rawState.stats?.achievementsClaimedCount ?? base.stats.achievementsClaimedCount,
      totalAchievementVB: rawState.stats?.totalAchievementVB ?? base.stats.totalAchievementVB,
      totalAchievementChips: rawState.stats?.totalAchievementChips ?? base.stats.totalAchievementChips,
      casino: rawState.stats?.casino ?? base.stats.casino
    },
    inventory: {
      items: Array.isArray(rawState.inventory?.items) ? rawState.inventory.items : base.inventory.items,
      page: rawState.inventory?.page ?? base.inventory.page,
      pageSize: rawState.inventory?.pageSize ?? base.inventory.pageSize,
      sort: rawState.inventory?.sort ?? base.inventory.sort,
      ascending: rawState.inventory?.ascending ?? base.inventory.ascending,
      selected: rawState.inventory?.selected ?? base.inventory.selected,
      multiSelectEnabled: rawState.inventory?.multiSelectEnabled ?? base.inventory.multiSelectEnabled,
      ownedChests: rawState.inventory?.ownedChests ?? base.inventory.ownedChests,
      openQueue: Array.isArray(rawState.inventory?.openQueue) ? rawState.inventory.openQueue : base.inventory.openQueue,
      recentDrops: Array.isArray(rawState.inventory?.recentDrops)
        ? rawState.inventory.recentDrops
        : base.inventory.recentDrops,
      auditLog: Array.isArray(rawState.inventory?.auditLog) ? rawState.inventory.auditLog : base.inventory.auditLog
    },
    shop: {
      discounts: Array.isArray(rawState.shop?.discounts) ? rawState.shop.discounts : base.shop.discounts,
      cooldowns: rawState.shop?.cooldowns && typeof rawState.shop.cooldowns === "object"
        ? rawState.shop.cooldowns
        : base.shop.cooldowns
    },
    achievements: {
      claimed: rawState.achievements?.claimed && typeof rawState.achievements.claimed === "object"
        ? rawState.achievements.claimed
        : base.achievements.claimed,
      lastClaimedAt: rawState.achievements?.lastClaimedAt && typeof rawState.achievements.lastClaimedAt === "object"
        ? rawState.achievements.lastClaimedAt
        : base.achievements.lastClaimedAt,
      bonuses: rawState.achievements?.bonuses && typeof rawState.achievements.bonuses === "object"
        ? rawState.achievements.bonuses
        : base.achievements.bonuses
    },
    upgrades: {
      owned: rawState.upgrades?.owned && typeof rawState.upgrades.owned === "object"
        ? rawState.upgrades.owned
        : base.upgrades.owned,
      totals: rawState.upgrades?.totals && typeof rawState.upgrades.totals === "object"
        ? rawState.upgrades.totals
        : base.upgrades.totals
    },
    casino: {
      maxBet: rawState.casino?.maxBet ?? base.casino.maxBet,
      coinflip: rawState.casino?.coinflip ?? base.casino.coinflip,
      slots: rawState.casino?.slots ?? base.casino.slots,
      jackpot: rawState.casino?.jackpot ?? base.casino.jackpot,
      log: Array.isArray(rawState.casino?.log) ? rawState.casino.log : base.casino.log
    },
    prestige: {
      count: rawState.prestige?.count ?? base.prestige.count,
      points: rawState.prestige?.points ?? base.prestige.points,
      xpMultiplier: rawState.prestige?.xpMultiplier ?? base.prestige.xpMultiplier
    }
  };

  sanitizeState(hydrated);
  return hydrated;
}

export function touchLastSeen(state, atMs = Date.now()) {
  state.meta.lastSeenAt = new Date(atMs);
}

export function touchLastSaved(state, atMs = Date.now()) {
  state.meta.lastSavedAt = new Date(atMs);
}

export function touchLastTick(state, atMs = Date.now()) {
  state.meta.lastTickAt = Math.max(0, Math.floor(safeNumber(atMs, Date.now())));
}

export function accruePlaytime(state, nowMs = Date.now()) {
  const now = Math.max(0, Math.floor(safeNumber(nowMs, Date.now())));
  const sessionStartedAt = Math.max(0, Math.floor(safeNumber(state.meta.sessionStartedAt, now)));
  const delta = now - sessionStartedAt;
  if (delta > 0) {
    state.meta.playtimeMs = Math.max(0, Math.floor(safeNumber(state.meta.playtimeMs, 0) + delta));
  }
  state.meta.sessionStartedAt = now;
  return delta > 0 ? delta : 0;
}

export function getAccumulatedPlaytimeMs(state, nowMs = Date.now()) {
  const now = Math.max(0, Math.floor(safeNumber(nowMs, Date.now())));
  const playtimeMs = Math.max(0, Math.floor(safeNumber(state.meta.playtimeMs, 0)));
  const sessionStartedAt = Math.max(0, Math.floor(safeNumber(state.meta.sessionStartedAt, now)));
  const liveDelta = Math.max(0, now - sessionStartedAt);
  return playtimeMs + liveDelta;
}

export function adjustOwnedChestCount(state, chestId, delta) {
  const current = Math.max(0, Math.floor(safeNumber(state.inventory.ownedChests[chestId], 0)));
  const next = Math.max(0, current + Math.floor(safeNumber(delta, 0)));
  state.inventory.ownedChests[chestId] = next;
  return next;
}

export function setChestCooldownEnd(state, chestId, cooldownEndMs) {
  state.shop.cooldowns[chestId] = Math.max(0, Math.floor(safeNumber(cooldownEndMs, 0)));
  return state.shop.cooldowns[chestId];
}

export function applyPrestigeResetInState(state, nowMs = Date.now()) {
  const currentLevel = Math.max(1, Math.floor(safeNumber(state?.xp?.level, 1)));
  if (currentLevel < PRESTIGE_CONFIG.unlockLevel) {
    return {
      ok: false,
      reason: `Prestige unlocks at level ${PRESTIGE_CONFIG.unlockLevel}.`,
      pointsGained: 0
    };
  }

  const pointsGained = computePrestigePointsForLevel(currentLevel);
  const currentXpMultiplier = Math.max(1, safeNumber(state?.prestige?.xpMultiplier, 1));
  const nextXpMultiplier = roundXp(currentXpMultiplier * PRESTIGE_CONFIG.xpMultiplierPerPrestige);

  state.prestige.count = Math.max(0, Math.floor(safeNumber(state?.prestige?.count, 0))) + 1;
  state.prestige.points = Math.max(0, Math.floor(safeNumber(state?.prestige?.points, 0))) + pointsGained;
  state.prestige.xpMultiplier = Math.max(1, nextXpMultiplier);

  state.xp.level = 1;
  state.xp.xp = 0;

  if (!state.upgrades || typeof state.upgrades !== "object" || Array.isArray(state.upgrades)) {
    state.upgrades = {
      owned: createUpgradeOwnedDefaults(),
      totals: createUpgradeTotalsDefaults()
    };
  }
  if (!state.upgrades.owned || typeof state.upgrades.owned !== "object" || Array.isArray(state.upgrades.owned)) {
    state.upgrades.owned = createUpgradeOwnedDefaults();
  }

  for (const upgrade of UPGRADE_CATALOG) {
    if (upgrade.category === "prestige") {
      continue;
    }
    state.upgrades.owned[upgrade.id] = 0;
  }

  state.shop.discounts = [];
  state.casino.maxBet = CASINO_CONFIG.baseMaxBet;
  state.rates.vbPerClick = BASE_VB_PER_CLICK;
  state.meta.pendingOfflineVB = 0;
  state.meta.pendingOfflineSeconds = 0;
  state.meta.pendingOfflineMultiplier = 0;
  state.meta.lastSeenAt = new Date(nowMs);
  state.meta.lastTickAt = Math.max(0, Math.floor(safeNumber(nowMs, Date.now())));

  recomputeDerivedTotals(state);

  return {
    ok: true,
    pointsGained,
    newPrestigeCount: state.prestige.count,
    newPrestigePoints: state.prestige.points,
    newXpMultiplier: state.prestige.xpMultiplier
  };
}



```

## File: $file
```js
import { AUTOSAVE_MS, SAVE_BACKUP_KEY, SAVE_KEY, VERSION } from "./config.js";
import { CHEST_IDS, UPGRADE_CATALOG } from "./data.js";
import { auditEconomyInvariant } from "./economy.js";
import { emit } from "./events.js";
import {
  accruePlaytime,
  createDefaultState,
  getState,
  hydrateState,
  setState,
  touchLastSaved,
  touchLastSeen,
  touchLastTick,
  updateState
} from "./state.js";
import { copyTextToClipboard, downloadTextFile, toFiniteNumber } from "./utils.js";

let autosaveIntervalId = null;
let persistTimerId = null;
let pendingSerializedState = null;

const REQUIRED_ROOT_KEYS = [
  "meta",
  "currencies",
  "rates",
  "xp",
  "settings",
  "stats",
  "inventory",
  "shop",
  "achievements",
  "upgrades",
  "casino",
  "prestige"
];
const MIGRATION_REQUIRED_ROOT_KEYS = REQUIRED_ROOT_KEYS.filter((key) => key !== "upgrades" && key !== "achievements");

const VALID_INVENTORY_SORTS = ["rarity", "value", "name"];
const REQUIRED_INVENTORY_PAGE_SIZE = 50;

const NUMERIC_PATHS = [
  "meta.pendingOfflineVB",
  "meta.pendingOfflineSeconds",
  "meta.pendingOfflineMultiplier",
  "meta.lastTickAt",
  "meta.clockWarningShownAt",
  "meta.playtimeMs",
  "meta.sessionStartedAt",
  "currencies.vb",
  "currencies.chips",
  "rates.vbPerClick",
  "rates.baseVbPerSecond",
  "rates.vbPerSecond",
  "xp.xp",
  "xp.level",
  "xp.totalXpEarned",
  "settings.soundVolume",
  "settings.autoSellThreshold",
  "settings.autoOpenIntervalMs",
  "stats.totalClicks",
  "stats.totalChestsOpened",
  "stats.totalDrops",
  "stats.totalVBSpent",
  "stats.totalChipsWagered",
  "stats.totalOfflineVB",
  "stats.totalVBEarnedFromSales",
  "stats.totalChipsFromConversions",
  "stats.totalXPFromClicks",
  "stats.totalXPFromChests",
  "stats.totalXPFromCasino",
  "stats.achievementsClaimedCount",
  "stats.totalAchievementVB",
  "stats.totalAchievementChips",
  "stats.casino.coinflipPlays",
  "stats.casino.coinflipWins",
  "stats.casino.slotsPlays",
  "stats.casino.slotsTotalWon",
  "stats.casino.jackpotPlays",
  "stats.casino.jackpotWins",
  "inventory.page",
  "inventory.pageSize",
  "upgrades.totals.clickAdd",
  "upgrades.totals.discountMult",
  "upgrades.totals.offlineMult",
  "upgrades.totals.xpMult",
  "upgrades.totals.maxBet",
  "achievements.bonuses.clickMult",
  "achievements.bonuses.vbpsMult",
  "achievements.bonuses.discountMult",
  "achievements.bonuses.xpMult",
  "achievements.bonuses.offlineMult",
  "casino.maxBet",
  "casino.coinflip.streak",
  "casino.coinflip.lastBet",
  "casino.slots.spinsRemaining",
  "casino.slots.lastWin",
  "prestige.count",
  "prestige.points",
  "prestige.xpMultiplier"
];

function readPath(target, path) {
  return path.split(".").reduce((value, key) => (value ? value[key] : undefined), target);
}

function parseVersion(rawVersion) {
  if (rawVersion === undefined || rawVersion === null || rawVersion === "") {
    return { text: "0.0", number: 0 };
  }

  const text = String(rawVersion).trim();
  if (!/^\d+(\.\d+)?$/.test(text)) {
    throw new Error("Invalid save version format.");
  }

  const numeric = Number(text);
  if (!Number.isFinite(numeric)) {
    throw new Error("Invalid save version value.");
  }

  return { text, number: numeric };
}

function assertRequiredRootKeys(candidate) {
  const missing = MIGRATION_REQUIRED_ROOT_KEYS.filter((key) => !(key in candidate));
  if (missing.length > 0) {
    throw new Error(`Missing required keys: ${missing.join(", ")}.`);
  }
}

function parseStorageJson(raw) {
  try {
    return JSON.parse(raw);
  } catch (error) {
    throw new Error(`Malformed save JSON: ${error.message}`);
  }
}

function validateOwnedChestsShape(state, errors) {
  const owned = state?.inventory?.ownedChests;
  if (!owned || typeof owned !== "object" || Array.isArray(owned)) {
    errors.push("inventory.ownedChests must be an object.");
    return;
  }

  for (const chestId of CHEST_IDS) {
    const value = toFiniteNumber(owned[chestId], Number.NaN);
    if (!Number.isFinite(value) || value < 0) {
      errors.push(`inventory.ownedChests.${chestId} must be a non-negative number.`);
    }
  }
}

function validateDiscountShape(state, errors) {
  const discounts = state?.shop?.discounts;
  if (!Array.isArray(discounts)) {
    errors.push("shop.discounts must be an array.");
    return;
  }

  for (const discount of discounts) {
    if (!discount || typeof discount !== "object") {
      errors.push("shop.discounts contains invalid entry.");
      continue;
    }

    const pct = toFiniteNumber(discount.pct ?? discount.percent, Number.NaN);
    if (!Number.isFinite(pct) || pct < 0 || pct > 0.95) {
      errors.push("shop.discounts pct must be between 0 and 0.95.");
    }
  }
}

function validateInventoryItems(state, errors) {
  const items = state?.inventory?.items;
  if (!Array.isArray(items)) {
    errors.push("Inventory items must be an array.");
    return;
  }

  for (const item of items) {
    if (!item || typeof item !== "object") {
      errors.push("Inventory item entry is invalid.");
      continue;
    }

    if (!item.uid || typeof item.uid !== "string") {
      errors.push("Inventory item missing uid.");
    }
    if (!item.weaponId || typeof item.weaponId !== "string") {
      errors.push("Inventory item missing weaponId.");
    }
    if (!item.name || typeof item.name !== "string") {
      errors.push("Inventory item missing name.");
    }
    if (!item.rarity || typeof item.rarity !== "string") {
      errors.push("Inventory item missing rarity.");
    }
    if (!Number.isFinite(toFiniteNumber(item.rarityRank, Number.NaN))) {
      errors.push("Inventory item rarityRank must be numeric.");
    }
    if (!Number.isFinite(toFiniteNumber(item.createdAtMs, Number.NaN))) {
      errors.push("Inventory item createdAtMs must be numeric.");
    }
    if (!item.sourceChestId || typeof item.sourceChestId !== "string") {
      errors.push("Inventory item missing sourceChestId.");
    }
    if (typeof item.sold !== "boolean") {
      errors.push("Inventory item sold must be boolean.");
    }
    if (typeof item.convertedToChips !== "boolean") {
      errors.push("Inventory item convertedToChips must be boolean.");
    }

    const baseValue = toFiniteNumber(item.baseValueVB ?? item.value, Number.NaN);
    if (!Number.isFinite(baseValue) || baseValue < 0) {
      errors.push("Inventory item base value must be a non-negative number.");
    }
  }
}

function validateInventorySelection(state, errors) {
  const selected = state?.inventory?.selected;
  if (!selected || typeof selected !== "object" || Array.isArray(selected)) {
    errors.push("inventory.selected must be an object.");
    return;
  }

  for (const [uid, isSelected] of Object.entries(selected)) {
    if (typeof uid !== "string" || uid.length === 0) {
      errors.push("inventory.selected contains an invalid uid.");
      continue;
    }

    if (isSelected !== true) {
      errors.push("inventory.selected values must be true.");
    }
  }
}

function validateCasinoStructure(state, errors) {
  if (!state.casino || typeof state.casino !== "object" || Array.isArray(state.casino)) {
    errors.push("casino must be an object.");
    return;
  }

  if (!state.casino.coinflip || typeof state.casino.coinflip !== "object") {
    errors.push("casino.coinflip must be an object.");
  }
  if (!state.casino.slots || typeof state.casino.slots !== "object") {
    errors.push("casino.slots must be an object.");
  }
  if (!state.casino.jackpot || typeof state.casino.jackpot !== "object") {
    errors.push("casino.jackpot must be an object.");
  }

  if (!Array.isArray(state.casino.log)) {
    errors.push("casino.log must be an array.");
  } else {
    for (const entry of state.casino.log) {
      if (!entry || typeof entry !== "object") {
        errors.push("casino.log contains invalid entry.");
        continue;
      }
      if (typeof entry.game !== "string") {
        errors.push("casino.log entry game must be a string.");
      }
      if (!Number.isFinite(toFiniteNumber(entry.ts, Number.NaN))) {
        errors.push("casino.log entry ts must be numeric.");
      }
    }
  }
}

function validateUpgradesStructure(state, errors) {
  if (!state.upgrades || typeof state.upgrades !== "object" || Array.isArray(state.upgrades)) {
    errors.push("upgrades must be an object.");
    return;
  }

  if (!state.upgrades.owned || typeof state.upgrades.owned !== "object" || Array.isArray(state.upgrades.owned)) {
    errors.push("upgrades.owned must be an object.");
    return;
  }

  if (!state.upgrades.totals || typeof state.upgrades.totals !== "object" || Array.isArray(state.upgrades.totals)) {
    errors.push("upgrades.totals must be an object.");
    return;
  }

  for (const upgrade of UPGRADE_CATALOG) {
    const ownedValue = toFiniteNumber(state.upgrades.owned[upgrade.id], Number.NaN);
    if (!Number.isFinite(ownedValue)) {
      errors.push(`upgrades.owned.${upgrade.id} must be numeric.`);
      continue;
    }

    if (ownedValue < 0 || ownedValue > upgrade.maxLevel) {
      errors.push(`upgrades.owned.${upgrade.id} out of range.`);
    }
  }
}

function validateAchievementsStructure(state, errors) {
  if (!state.achievements || typeof state.achievements !== "object" || Array.isArray(state.achievements)) {
    errors.push("achievements must be an object.");
    return;
  }

  if (!state.achievements.claimed || typeof state.achievements.claimed !== "object" || Array.isArray(state.achievements.claimed)) {
    errors.push("achievements.claimed must be an object.");
  }
  if (!state.achievements.lastClaimedAt || typeof state.achievements.lastClaimedAt !== "object" || Array.isArray(state.achievements.lastClaimedAt)) {
    errors.push("achievements.lastClaimedAt must be an object.");
  }
  if (!state.achievements.bonuses || typeof state.achievements.bonuses !== "object" || Array.isArray(state.achievements.bonuses)) {
    errors.push("achievements.bonuses must be an object.");
  }
}

function coerceCandidate(rawCandidate) {
  const migrated = migrateState(rawCandidate);
  const validation = validateState(migrated.state);
  if (!validation.ok) {
    throw new Error(validation.errors.join(" | "));
  }
  return migrated;
}

function toErrorList(error) {
  if (!error) {
    return ["Unknown error."];
  }
  const message = String(error.message ?? error);
  const split = message
    .split("|")
    .map((line) => line.trim())
    .filter(Boolean);
  if (split.length > 0) {
    return split;
  }
  return [message];
}

export function validateImportText(rawText) {
  if (!rawText || typeof rawText !== "string") {
    return { ok: false, errors: ["Import text is empty."] };
  }

  try {
    const parsed = parseStorageJson(rawText);
    const { state } = coerceCandidate(parsed);
    return { ok: true, state, errors: [] };
  } catch (error) {
    return { ok: false, errors: toErrorList(error) };
  }
}

function formatExportStamp(date) {
  const year = date.getFullYear();
  const month = String(date.getMonth() + 1).padStart(2, "0");
  const day = String(date.getDate()).padStart(2, "0");
  const hour = String(date.getHours()).padStart(2, "0");
  const minute = String(date.getMinutes()).padStart(2, "0");
  return `${year}-${month}-${day}_${hour}${minute}`;
}

function persistStateSnapshot(state) {
  localStorage.setItem(SAVE_KEY, JSON.stringify(state));
}

function flushPendingPersist() {
  if (pendingSerializedState === null) {
    return;
  }
  localStorage.setItem(SAVE_KEY, pendingSerializedState);
  pendingSerializedState = null;
}

function schedulePersistStateSnapshot(state, immediate = false) {
  if (immediate) {
    if (persistTimerId !== null) {
      clearTimeout(persistTimerId);
      persistTimerId = null;
    }
    pendingSerializedState = null;
    persistStateSnapshot(state);
    return;
  }

  pendingSerializedState = JSON.stringify(state);
  if (persistTimerId !== null) {
    return;
  }

  persistTimerId = window.setTimeout(() => {
    persistTimerId = null;
    flushPendingPersist();
  }, 120);
}

function shouldDebounceSave(reason) {
  const safeReason = String(reason ?? "");
  return safeReason === "click"
    || safeReason.startsWith("qa-open-")
    || safeReason === "auto-sell-apply-now";
}

export function validateState(state) {
  const errors = [];

  if (!state || typeof state !== "object") {
    return { ok: false, errors: ["State must be an object."] };
  }

  for (const key of REQUIRED_ROOT_KEYS) {
    if (!(key in state)) {
      errors.push(`Missing root key "${key}".`);
    }
  }

  if (state.meta?.version !== VERSION) {
    errors.push(`Expected version ${VERSION}, received ${state.meta?.version ?? "none"}.`);
  }

  for (const path of NUMERIC_PATHS) {
    const value = readPath(state, path);
    if (!Number.isFinite(toFiniteNumber(value, Number.NaN))) {
      errors.push(`Invalid numeric value at "${path}".`);
    }
  }

  if (typeof state.settings?.showEconomyDebug !== "boolean") {
    errors.push("settings.showEconomyDebug must be a boolean.");
  }
  if (typeof state.settings?.showDeveloperQA !== "boolean") {
    errors.push("settings.showDeveloperQA must be a boolean.");
  }
  if (typeof state.settings?.sound !== "boolean") {
    errors.push("settings.sound must be a boolean.");
  }
  if (typeof state.settings?.animations !== "boolean") {
    errors.push("settings.animations must be a boolean.");
  }
  if (typeof state.settings?.casinoSafety !== "boolean") {
    errors.push("settings.casinoSafety must be a boolean.");
  }
  if (typeof state.settings?.autoSellEnabled !== "boolean") {
    errors.push("settings.autoSellEnabled must be a boolean.");
  }
  if (typeof state.settings?.autoOpenEnabled !== "boolean") {
    errors.push("settings.autoOpenEnabled must be a boolean.");
  }
  if (typeof state.settings?.reduceMotion !== "boolean") {
    errors.push("settings.reduceMotion must be a boolean.");
  }
  if (typeof state.settings?.autoOpenChestId !== "string") {
    errors.push("settings.autoOpenChestId must be a string.");
  } else if (!CHEST_IDS.includes(state.settings.autoOpenChestId)) {
    errors.push(`settings.autoOpenChestId must be one of: ${CHEST_IDS.join(", ")}.`);
  }
  const soundVolume = toFiniteNumber(state.settings?.soundVolume, Number.NaN);
  if (!Number.isFinite(soundVolume) || soundVolume < 0 || soundVolume > 1) {
    errors.push("settings.soundVolume must be between 0 and 1.");
  }
  const autoOpenIntervalMs = toFiniteNumber(state.settings?.autoOpenIntervalMs, Number.NaN);
  if (!Number.isFinite(autoOpenIntervalMs) || autoOpenIntervalMs < 200 || autoOpenIntervalMs > 5000) {
    errors.push("settings.autoOpenIntervalMs must be between 200 and 5000.");
  }

  validateInventoryItems(state, errors);
  validateInventorySelection(state, errors);
  validateUpgradesStructure(state, errors);
  validateAchievementsStructure(state, errors);
  validateCasinoStructure(state, errors);

  if (typeof state.inventory?.multiSelectEnabled !== "boolean") {
    errors.push("inventory.multiSelectEnabled must be a boolean.");
  }
  if (!VALID_INVENTORY_SORTS.includes(state.inventory?.sort)) {
    errors.push(`inventory.sort must be one of: ${VALID_INVENTORY_SORTS.join(", ")}.`);
  }
  if (toFiniteNumber(state.inventory?.pageSize, Number.NaN) !== REQUIRED_INVENTORY_PAGE_SIZE) {
    errors.push(`inventory.pageSize must be ${REQUIRED_INVENTORY_PAGE_SIZE}.`);
  }

  if (!Array.isArray(state.inventory?.openQueue)) {
    errors.push("Inventory openQueue must be an array.");
  }
  if (!Array.isArray(state.inventory?.recentDrops)) {
    errors.push("Inventory recentDrops must be an array.");
  }
  if (!Array.isArray(state.inventory?.auditLog)) {
    errors.push("Inventory auditLog must be an array.");
  }
  if (!Array.isArray(state.shop?.discounts)) {
    errors.push("Shop discounts must be an array.");
  }
  if (!state.shop?.cooldowns || typeof state.shop.cooldowns !== "object") {
    errors.push("Shop cooldowns must be an object.");
  }

  validateOwnedChestsShape(state, errors);
  validateDiscountShape(state, errors);

  const invariantViolations = auditEconomyInvariant(state);
  for (const violation of invariantViolations) {
    errors.push(`Invariant violation: ${violation}`);
  }

  return {
    ok: errors.length === 0,
    errors
  };
}

export function migrateState(candidate) {
  if (!candidate || typeof candidate !== "object") {
    throw new Error("Save payload must be a JSON object.");
  }

  assertRequiredRootKeys(candidate);

  const saveVersion = parseVersion(candidate.meta?.version);
  const currentVersion = parseVersion(VERSION);
  if (saveVersion.number > currentVersion.number) {
    throw new Error(`Save version ${saveVersion.text} is newer than supported ${VERSION}.`);
  }

  const hydrated = hydrateState(candidate);
  hydrated.meta.version = VERSION;

  const changed = saveVersion.text !== VERSION
    || !("pendingOfflineVB" in (candidate.meta ?? {}))
    || !("pendingOfflineSeconds" in (candidate.meta ?? {}))
    || !("pendingOfflineMultiplier" in (candidate.meta ?? {}))
    || !("lastTickAt" in (candidate.meta ?? {}))
    || !("clockWarningShownAt" in (candidate.meta ?? {}))
    || !("playtimeMs" in (candidate.meta ?? {}))
    || !("sessionStartedAt" in (candidate.meta ?? {}))
    || !("baseVbPerSecond" in (candidate.rates ?? {}))
    || !("totalXpEarned" in (candidate.xp ?? {}))
    || !("totalOfflineVB" in (candidate.stats ?? {}))
    || !("totalDrops" in (candidate.stats ?? {}))
    || !("totalVBEarnedFromSales" in (candidate.stats ?? {}))
    || !("totalChipsFromConversions" in (candidate.stats ?? {}))
    || !("totalXPFromClicks" in (candidate.stats ?? {}))
    || !("totalXPFromChests" in (candidate.stats ?? {}))
    || !("totalXPFromCasino" in (candidate.stats ?? {}))
    || !("achievementsClaimedCount" in (candidate.stats ?? {}))
    || !("totalAchievementVB" in (candidate.stats ?? {}))
    || !("totalAchievementChips" in (candidate.stats ?? {}))
    || !("casino" in (candidate.stats ?? {}))
    || !("coinflipPlays" in (candidate.stats?.casino ?? {}))
    || !("coinflipWins" in (candidate.stats?.casino ?? {}))
    || !("slotsPlays" in (candidate.stats?.casino ?? {}))
    || !("slotsTotalWon" in (candidate.stats?.casino ?? {}))
    || !("jackpotPlays" in (candidate.stats?.casino ?? {}))
    || !("jackpotWins" in (candidate.stats?.casino ?? {}))
    || !("showEconomyDebug" in (candidate.settings ?? {}))
    || !("soundVolume" in (candidate.settings ?? {}))
    || !("autoSellEnabled" in (candidate.settings ?? {}))
    || !("autoSellThreshold" in (candidate.settings ?? {}))
    || !("autoOpenEnabled" in (candidate.settings ?? {}))
    || !("autoOpenChestId" in (candidate.settings ?? {}))
    || !("autoOpenIntervalMs" in (candidate.settings ?? {}))
    || !("showDeveloperQA" in (candidate.settings ?? {}))
    || !("animations" in (candidate.settings ?? {}))
    || !("casinoSafety" in (candidate.settings ?? {}))
    || !("reduceMotion" in (candidate.settings ?? {}))
    || !("ownedChests" in (candidate.inventory ?? {}))
    || !("selected" in (candidate.inventory ?? {}))
    || !("multiSelectEnabled" in (candidate.inventory ?? {}))
    || !("openQueue" in (candidate.inventory ?? {}))
    || !("recentDrops" in (candidate.inventory ?? {}))
    || !("auditLog" in (candidate.inventory ?? {}))
    || !("achievements" in (candidate ?? {}))
    || !("claimed" in (candidate.achievements ?? {}))
    || !("lastClaimedAt" in (candidate.achievements ?? {}))
    || !("bonuses" in (candidate.achievements ?? {}))
    || !("clickMult" in (candidate.achievements?.bonuses ?? {}))
    || !("vbpsMult" in (candidate.achievements?.bonuses ?? {}))
    || !("discountMult" in (candidate.achievements?.bonuses ?? {}))
    || !("xpMult" in (candidate.achievements?.bonuses ?? {}))
    || !("offlineMult" in (candidate.achievements?.bonuses ?? {}))
    || !("upgrades" in (candidate ?? {}))
    || !("owned" in (candidate.upgrades ?? {}))
    || !("totals" in (candidate.upgrades ?? {}))
    || !("clickAdd" in (candidate.upgrades?.totals ?? {}))
    || !("discountMult" in (candidate.upgrades?.totals ?? {}))
    || !("offlineMult" in (candidate.upgrades?.totals ?? {}))
    || !("xpMult" in (candidate.upgrades?.totals ?? {}))
    || !("maxBet" in (candidate.upgrades?.totals ?? {}))
    || !("coinflip" in (candidate.casino ?? {}))
    || !("slots" in (candidate.casino ?? {}))
    || !("jackpot" in (candidate.casino ?? {}))
    || !("log" in (candidate.casino ?? {}))
    || !("lastResult" in (candidate.casino?.coinflip ?? {}))
    || !("streak" in (candidate.casino?.coinflip ?? {}))
    || !("lastBet" in (candidate.casino?.coinflip ?? {}))
    || !("lastSpin" in (candidate.casino?.slots ?? {}))
    || !("autoSpinOn" in (candidate.casino?.slots ?? {}))
    || !("autoSpinUntilStop" in (candidate.casino?.slots ?? {}))
    || !("spinsRemaining" in (candidate.casino?.slots ?? {}))
    || !("lastWin" in (candidate.casino?.slots ?? {}))
    || !("lastSymbol" in (candidate.casino?.slots ?? {}))
    || !("currentLobby" in (candidate.casino?.jackpot ?? {}))
    || !("lastWinner" in (candidate.casino?.jackpot ?? {}))
    || !("lastRound" in (candidate.casino?.jackpot ?? {}))
    || candidate.inventory?.pageSize !== REQUIRED_INVENTORY_PAGE_SIZE
    || !VALID_INVENTORY_SORTS.includes(candidate.inventory?.sort)
    || (Array.isArray(candidate.shop?.discounts)
      && candidate.shop.discounts.some((discount) => discount && typeof discount === "object" && !("pct" in discount)))
    || CHEST_IDS.some((chestId) => !((candidate.inventory?.ownedChests ?? {})?.hasOwnProperty?.(chestId)))
    || CHEST_IDS.some((chestId) => !((candidate.shop?.cooldowns ?? {})?.hasOwnProperty?.(chestId)))
    || UPGRADE_CATALOG.some((upgrade) => !((candidate.upgrades?.owned ?? {})?.hasOwnProperty?.(upgrade.id)));

  return {
    state: hydrated,
    changed
  };
}

export function inspectSave() {
  flushPendingPersist();
  const raw = localStorage.getItem(SAVE_KEY);
  if (!raw) {
    return {
      hasSave: false,
      hasValidSave: false,
      firstLaunch: true,
      version: null,
      lastSavedAt: null,
      lastSeenAt: null,
      error: "No save found."
    };
  }

  let parsed = null;
  try {
    parsed = parseStorageJson(raw);
    const { state, changed } = coerceCandidate(parsed);
    return {
      hasSave: true,
      hasValidSave: true,
      firstLaunch: false,
      version: state.meta.version,
      lastSavedAt: state.meta.lastSavedAt,
      lastSeenAt: state.meta.lastSeenAt,
      state,
      changed,
      error: ""
    };
  } catch (error) {
    return {
      hasSave: true,
      hasValidSave: false,
      firstLaunch: true,
      version: parsed?.meta?.version ? String(parsed.meta.version) : null,
      lastSavedAt: parsed?.meta?.lastSavedAt ?? null,
      lastSeenAt: parsed?.meta?.lastSeenAt ?? null,
      error: error.message
    };
  }
}

export function loadState() {
  const info = inspectSave();
  if (!info.hasValidSave || !info.state) {
    return null;
  }

  setState(info.state);

  if (info.changed) {
    persistStateSnapshot(getState());
  }

  emit("save:loaded", { at: new Date() });
  return getState();
}

export function hasBackupSave() {
  return Boolean(localStorage.getItem(SAVE_BACKUP_KEY));
}

export function backupCurrentSave() {
  flushPendingPersist();
  const currentRaw = localStorage.getItem(SAVE_KEY);
  if (!currentRaw) {
    return false;
  }
  localStorage.setItem(SAVE_BACKUP_KEY, currentRaw);
  return true;
}

export function clearBackupSave() {
  localStorage.removeItem(SAVE_BACKUP_KEY);
}

export function saveState(options = {}) {
  const {
    updateLastSeen = false,
    touchSaveTimestamp = true,
    reason = "manual",
    trackPlaytime = true
  } = options;

  try {
    const nowMs = Date.now();
    updateState((state) => {
      if (trackPlaytime) {
        accruePlaytime(state, nowMs);
      }
      touchLastTick(state, nowMs);
      if (touchSaveTimestamp) {
        touchLastSaved(state, nowMs);
      }
      if (updateLastSeen) {
        touchLastSeen(state, nowMs);
      }
    });
    const snapshot = getState();
    schedulePersistStateSnapshot(snapshot, !shouldDebounceSave(reason));
    emit("save:saved", { at: new Date(nowMs), reason });
    return true;
  } catch (error) {
    emit("notify", { type: "error", message: `Save failed: ${error.message}` });
    return false;
  }
}

export function importSave(rawText, options = {}) {
  const backupCurrent = options.backupCurrent !== false;
  const validation = validateImportText(rawText);
  if (!validation.ok) {
    throw new Error(validation.errors.slice(0, 10).join("\n"));
  }

  if (backupCurrent) {
    backupCurrentSave();
  }

  setState(validation.state);
  updateState((state) => {
    state.meta.sessionStartedAt = Date.now();
  });
  saveState({ reason: "import", trackPlaytime: false });
  emit("save:imported", { at: new Date() });
  emit("notify", { type: "success", message: "Save imported." });
  return getState();
}

export function restoreBackupSave() {
  const backupRaw = localStorage.getItem(SAVE_BACKUP_KEY);
  if (!backupRaw) {
    throw new Error("No backup save found.");
  }

  const validation = validateImportText(backupRaw);
  if (!validation.ok) {
    throw new Error(validation.errors.slice(0, 10).join("\n"));
  }

  setState(validation.state);
  updateState((state) => {
    state.meta.sessionStartedAt = Date.now();
  });
  saveState({ reason: "restore-backup", trackPlaytime: false });
  emit("notify", { type: "success", message: "Backup restored." });
  return getState();
}

export function exportSave() {
  const inspected = inspectSave();
  let stateToExport = null;

  if (inspected.hasValidSave && inspected.state) {
    stateToExport = inspected.state;
  } else {
    const current = getState();
    const validation = validateState(current);
    if (!validation.ok) {
      throw new Error("No valid save is available to export.");
    }
    stateToExport = current;
  }

  const timestamp = formatExportStamp(new Date());
  const filename = `FNCC_save_${timestamp}.json`;
  downloadTextFile(filename, JSON.stringify(stateToExport, null, 2));
  emit("notify", { type: "success", message: "Save exported." });
}

export function getSaveText() {
  const inspected = inspectSave();
  if (inspected.hasValidSave && inspected.state) {
    return JSON.stringify(inspected.state, null, 2);
  }

  const current = getState();
  const validation = validateState(current);
  if (!validation.ok) {
    throw new Error("No valid save is available.");
  }
  return JSON.stringify(current, null, 2);
}

export async function copySaveToClipboard() {
  const text = getSaveText();
  await copyTextToClipboard(text);
  emit("notify", { type: "success", message: "Save copied to clipboard." });
  return text;
}

export function resetSave(options = {}) {
  const clearBackup = options.clearBackup !== false;
  if (persistTimerId !== null) {
    clearTimeout(persistTimerId);
    persistTimerId = null;
  }
  pendingSerializedState = null;
  localStorage.removeItem(SAVE_KEY);
  if (clearBackup) {
    clearBackupSave();
  }
  setState(createDefaultState());
  emit("notify", { type: "success", message: "Save reset." });
}

export function startAutosave() {
  if (autosaveIntervalId !== null) {
    return;
  }

  autosaveIntervalId = window.setInterval(() => {
    saveState({ reason: "autosave" });
  }, AUTOSAVE_MS);
}

export function stopAutosave() {
  if (autosaveIntervalId !== null) {
    clearInterval(autosaveIntervalId);
    autosaveIntervalId = null;
  }

  if (persistTimerId !== null) {
    clearTimeout(persistTimerId);
    persistTimerId = null;
  }
  flushPendingPersist();
}



```

## File: $file
```js

import { subscribe } from "./events.js";
import {
  CASINO_CONFIG,
  CHEST_CATALOG,
  CHEST_RARITY_DISTRIBUTIONS,
  CHIP_PACKS,
  SLOT_RTP_SCALE,
  SLOT_SYMBOLS,
  UPGRADE_CATEGORY_META
} from "./data.js";
import { buildInventoryView } from "./inventory.js";
import {
  computeAchievementProgress,
  getAchievementBonusDescriptions,
  getAchievementCatalog,
  isAchievementClaimed
} from "./achievements.js";
import {
  formatUpgradeEffectText,
  getOwnedUpgradeLevel,
  getUpgradeCatalog,
  getUpgradeFailureReason
} from "./upgrades.js";
import {
  computeChestPricingDetails,
  createDiscountMathDetails,
  getChestCooldownRemainingMs,
  getChestCooldownRemainingSeconds,
  getOwnedChestCount
} from "./shop.js";
import {
  clamp,
  formatClockTime,
  formatDurationHHMMSS,
  formatNumber,
  safeNumber,
  toFiniteNumber
} from "./utils.js";
import { getPrestigePreview, getXpProgressFromState } from "./xp.js";

const refs = {};

const runtime = {
  actions: null,
  currentTab: "earn",
  modalConfig: null,
  modalFocusables: [],
  previousFocusedElement: null,
  chestDom: new Map(),
  ownedChestDom: new Map(),
  upgradeDom: new Map(),
  upgradeCategoryDom: new Map(),
  upgradesActiveCategory: UPGRADE_CATEGORY_META[0]?.id ?? "money_per_click",
  achievementFilter: "all",
  lastCasinoResult: "-",
  discountDetailsExpanded: false,
  slotsTableExpanded: false,
  openingChests: new Set(),
  activeReveal: null,
  inventorySearchQuery: "",
  lastInventoryBulkSummary: "No bulk action yet.",
  lastVisibleInventoryUids: [],
  casinoActiveGame: "coinflip",
  coinflipChoice: "heads",
  slotFinalReels: ["❓", "❓", "❓"],
  slotsSpinTimer: null,
  jackpotSpinTimer: null,
  lastRenderedState: null
};

function cacheRefs() {
  refs.startScreen = document.getElementById("start-screen");
  refs.gameScreen = document.getElementById("game-screen");

  refs.continueBtn = document.getElementById("continue-btn");
  refs.newGameBtn = document.getElementById("new-game-btn");
  refs.importSaveBtn = document.getElementById("import-save-btn");
  refs.exportSaveBtn = document.getElementById("export-save-btn");
  refs.resetSaveBtn = document.getElementById("reset-save-btn");
  refs.startSettingsBtn = document.getElementById("start-settings-btn");

  refs.saveStatusFound = document.getElementById("save-status-found");
  refs.saveStatusVersion = document.getElementById("save-status-version");
  refs.saveStatusLastSaved = document.getElementById("save-status-last-saved");
  refs.saveStatusLastSeen = document.getElementById("save-status-last-seen");
  refs.saveStatusMessage = document.getElementById("save-status-message");

  refs.offlinePanel = document.getElementById("offline-panel");
  refs.offlinePanelText = document.getElementById("offline-panel-text");
  refs.offlineCollectBtn = document.getElementById("offline-collect-btn");
  refs.offlineDismissBtn = document.getElementById("offline-dismiss-btn");

  refs.headerVb = document.getElementById("header-vb");
  refs.headerChips = document.getElementById("header-chips");
  refs.headerLevel = document.getElementById("header-level");
  refs.headerPrestige = document.getElementById("header-prestige");
  refs.headerXpLabel = document.getElementById("header-xp-label");
  refs.headerXpFill = document.getElementById("header-xp-fill");
  refs.headerXpBar = refs.headerXpFill?.closest(".xp-bar") ?? null;

  refs.tabButtons = Array.from(document.querySelectorAll(".tab-btn"));
  refs.panels = new Map(
    Array.from(document.querySelectorAll(".tab-panel")).map((panel) => [panel.id.replace("panel-", ""), panel])
  );

  refs.earnVbTotal = document.getElementById("earn-vb-total");
  refs.earnVbPerClick = document.getElementById("earn-vb-per-click");
  refs.earnVbPerSecond = document.getElementById("earn-vb-per-second");
  refs.earnNetVBPerMinute = document.getElementById("earn-net-vb-per-minute");
  refs.earnClicksPerMinute = document.getElementById("earn-clicks-per-minute");
  refs.earnOfflineMultiplier = document.getElementById("earn-offline-multiplier");
  refs.earnOfflineCap = document.getElementById("earn-offline-cap");
  refs.vbClickBtn = document.getElementById("vb-click-btn");
  refs.debugPanel = document.getElementById("economy-debug-panel");
  refs.debugLastSeen = document.getElementById("debug-last-seen");
  refs.debugLastTick = document.getElementById("debug-last-tick");
  refs.debugPendingOfflineVB = document.getElementById("debug-pending-offline-vb");
  refs.debugOfflineSecondsPreview = document.getElementById("debug-offline-seconds-preview");
  refs.debugInvariantsStatus = document.getElementById("debug-invariants-status");

  refs.shopItems = document.getElementById("shop-items");

  refs.inventoryTotalItems = document.getElementById("inventory-total-items");
  refs.inventoryUnsoldItems = document.getElementById("inventory-unsold-items");
  refs.inventoryTotalValue = document.getElementById("inventory-total-value");
  refs.inventorySaleValue = document.getElementById("inventory-sale-value");
  refs.inventorySort = document.getElementById("inventory-sort");
  refs.inventoryDirectionBtn = document.getElementById("inventory-direction-btn");
  refs.inventorySearch = document.getElementById("inventory-search");
  refs.inventoryMultiToggle = document.getElementById("inventory-multi-toggle");
  refs.inventorySelectAllPageBtn = document.getElementById("inventory-select-all-page-btn");
  refs.inventoryClearSelectionBtn = document.getElementById("inventory-clear-selection-btn");
  refs.inventorySelectedSummary = document.getElementById("inventory-selected-summary");
  refs.inventorySelectedCount = document.getElementById("inventory-selected-count");
  refs.inventorySelectedBase = document.getElementById("inventory-selected-base");
  refs.inventorySelectedSell = document.getElementById("inventory-selected-sell");
  refs.inventorySelectedChips = document.getElementById("inventory-selected-chips");
  refs.inventoryBulkThreshold = document.getElementById("inventory-bulk-threshold");
  refs.inventoryBulkBelowBtn = document.getElementById("inventory-bulk-below-btn");
  refs.inventoryBulkRarity = document.getElementById("inventory-bulk-rarity");
  refs.inventoryBulkRarityBtn = document.getElementById("inventory-bulk-rarity-btn");
  refs.inventoryBulkSummary = document.getElementById("inventory-bulk-summary");
  refs.inventoryEmpty = document.getElementById("inventory-empty");
  refs.inventoryList = document.getElementById("inventory-list");
  refs.inventoryPrevBtn = document.getElementById("inventory-prev-btn");
  refs.inventoryNextBtn = document.getElementById("inventory-next-btn");
  refs.inventoryPageLabel = document.getElementById("inventory-page-label");
  refs.inventoryJumpInput = document.getElementById("inventory-jump-input");
  refs.inventoryJumpBtn = document.getElementById("inventory-jump-btn");

  refs.casinoChips = document.getElementById("casino-chips");
  refs.casinoMaxBet = document.getElementById("casino-max-bet");
  refs.casinoLastResult = document.getElementById("casino-last-result");
  refs.casinoConvertSelectedBtn = document.getElementById("casino-convert-selected-btn");
  refs.casinoConvertSelectedMeta = document.getElementById("casino-convert-selected-meta");
  refs.casinoGameTabs = Array.from(document.querySelectorAll("[data-casino-tab]"));
  refs.casinoGamePanels = new Map([
    ["coinflip", document.getElementById("casino-panel-coinflip")],
    ["slots", document.getElementById("casino-panel-slots")],
    ["jackpot", document.getElementById("casino-panel-jackpot")]
  ]);
  refs.casinoLogList = document.getElementById("casino-log-list");

  refs.casinoCoin = document.getElementById("casino-coinflip-coin");
  refs.casinoCoinflipBet = document.getElementById("casino-coinflip-bet");
  refs.casinoCoinflipHeadsBtn = document.getElementById("casino-coinflip-heads-btn");
  refs.casinoCoinflipTailsBtn = document.getElementById("casino-coinflip-tails-btn");
  refs.casinoCoinflipPlayBtn = document.getElementById("casino-coinflip-play-btn");
  refs.casinoCoinflipLastResult = document.getElementById("casino-coinflip-last-result");
  refs.casinoCoinflipStreak = document.getElementById("casino-coinflip-streak");
  refs.casinoCoinflipLastBet = document.getElementById("casino-coinflip-last-bet");

  refs.casinoSlotsBet = document.getElementById("casino-slots-bet");
  refs.casinoSlotsMaxBtn = document.getElementById("casino-slots-max-btn");
  refs.casinoSlotsSpinBtn = document.getElementById("casino-slots-spin-btn");
  refs.casinoSlotsAutoBtn = document.getElementById("casino-slots-auto-btn");
  refs.casinoSlotsStopBtn = document.getElementById("casino-slots-stop-btn");
  refs.casinoSlotsTableToggle = document.getElementById("casino-slots-table-toggle");
  refs.casinoSlotsTable = document.getElementById("casino-slots-table");
  refs.casinoSlotsLastSymbol = document.getElementById("casino-slots-last-symbol");
  refs.casinoSlotsLastWin = document.getElementById("casino-slots-last-win");
  refs.casinoReels = [
    document.getElementById("casino-reel-1"),
    document.getElementById("casino-reel-2"),
    document.getElementById("casino-reel-3")
  ];

  refs.casinoJackpotEntry = document.getElementById("casino-jackpot-entry");
  refs.casinoJackpotEnterBtn = document.getElementById("casino-jackpot-enter-btn");
  refs.casinoJackpotStartBtn = document.getElementById("casino-jackpot-start-btn");
  refs.casinoJackpotPlayAgainBtn = document.getElementById("casino-jackpot-play-again-btn");
  refs.casinoJackpotWheel = document.getElementById("casino-jackpot-wheel");
  refs.casinoJackpotLobby = document.getElementById("casino-jackpot-lobby");
  refs.casinoJackpotLastWinner = document.getElementById("casino-jackpot-last-winner");
  refs.casinoJackpotTotalPot = document.getElementById("casino-jackpot-total-pot");
  refs.casinoJackpotPlayerNet = document.getElementById("casino-jackpot-player-net");
  refs.chipPackButtons = Array.from(document.querySelectorAll(".chip-pack-btn"));

  refs.upgradeItems = document.getElementById("upgrade-items");
  refs.prestigeCurrentLevel = document.getElementById("prestige-current-level");
  refs.prestigeCount = document.getElementById("prestige-count");
  refs.prestigePoints = document.getElementById("prestige-points");
  refs.prestigePointsGain = document.getElementById("prestige-points-gain");
  refs.prestigeXpMult = document.getElementById("prestige-xp-mult");
  refs.prestigeNextXpMult = document.getElementById("prestige-next-xp-mult");
  refs.prestigeStatusLine = document.getElementById("prestige-status-line");
  refs.prestigeBtn = document.getElementById("prestige-btn");

  refs.achievementItems = document.getElementById("achievement-items");

  refs.settingSound = document.getElementById("setting-sound");
  refs.settingSoundVolume = document.getElementById("setting-soundVolume");
  refs.settingSoundVolumeLabel = document.getElementById("setting-sound-volume-label");
  refs.settingsTestSoundBtn = document.getElementById("settings-test-sound-btn");
  refs.settingAnimations = document.getElementById("setting-animations");
  refs.settingReduceMotion = document.getElementById("setting-reduceMotion");
  refs.settingCasinoSafety = document.getElementById("setting-casinoSafety");
  refs.settingAutoOpenEnabled = document.getElementById("setting-autoOpenEnabled");
  refs.settingAutoOpenChestId = document.getElementById("setting-autoOpenChestId");
  refs.settingAutoOpenInterval = document.getElementById("setting-autoOpenInterval");
  refs.settingAutoOpenIntervalLabel = document.getElementById("setting-auto-open-interval-label");
  refs.settingsAutoOpenToggleBtn = document.getElementById("settings-auto-open-toggle-btn");
  refs.settingsAutoOpenStatus = document.getElementById("settings-auto-open-status");
  refs.settingAutoSellEnabled = document.getElementById("setting-autoSellEnabled");
  refs.settingAutoSellThreshold = document.getElementById("setting-autoSellThreshold");
  refs.settingsAutoSellApplyBtn = document.getElementById("settings-auto-sell-apply-btn");
  refs.settingsAutoSellPreview = document.getElementById("settings-auto-sell-preview");
  refs.settingShowEconomyDebug = document.getElementById("setting-showEconomyDebug");
  refs.settingShowDeveloperQA = document.getElementById("setting-showDeveloperQA");
  refs.settingsImportBtn = document.getElementById("settings-import-btn");
  refs.settingsExportBtn = document.getElementById("settings-export-btn");
  refs.settingsCopyBtn = document.getElementById("settings-copy-btn");
  refs.settingsPasteBtn = document.getElementById("settings-paste-btn");
  refs.settingsRestoreBackupBtn = document.getElementById("settings-restore-backup-btn");
  refs.settingsResetBtn = document.getElementById("settings-reset-btn");
  refs.settingsDataVersion = document.getElementById("settings-data-version");
  refs.settingsDataLastSaved = document.getElementById("settings-data-last-saved");
  refs.settingsDataLastSeen = document.getElementById("settings-data-last-seen");
  refs.settingsDataPlaytime = document.getElementById("settings-data-playtime");
  refs.settingsDeveloperQAPanel = document.getElementById("settings-developer-qa-panel");
  refs.settingsQaGiveVbBtn = document.getElementById("settings-qa-give-vb-btn");
  refs.settingsQaGiveChipsBtn = document.getElementById("settings-qa-give-chips-btn");
  refs.settingsQaGiveChestsBtn = document.getElementById("settings-qa-give-chests-btn");
  refs.settingsQaOpen50StandardBtn = document.getElementById("settings-qa-open-50-standard-btn");
  refs.settingsQaSimOfflineBtn = document.getElementById("settings-qa-sim-offline-btn");

  refs.modalBackdrop = document.getElementById("modal-backdrop");
  refs.modalTitle = document.getElementById("modal-title");
  refs.modalMessage = document.getElementById("modal-message");
  refs.modalErrorList = document.getElementById("modal-error-list");
  refs.modalCheckboxRow = document.getElementById("modal-checkbox-row");
  refs.modalCheckboxLabel = document.getElementById("modal-checkbox-label");
  refs.modalCheckbox = document.getElementById("modal-checkbox");
  refs.modalInput = document.getElementById("modal-input");
  refs.modalCancelBtn = document.getElementById("modal-cancel-btn");
  refs.modalConfirmBtn = document.getElementById("modal-confirm-btn");

  refs.toastContainer = document.getElementById("toast-container");

  refs.chestOverlay = document.getElementById("chest-open-overlay");
  refs.chestOpeningStage = document.getElementById("chest-opening-stage");
  refs.chestRevealStage = document.getElementById("chest-reveal-stage");
  refs.chestOpeningTitle = document.getElementById("chest-opening-title");
  refs.chestOpeningImage = document.getElementById("chest-opening-image");
  refs.chestOpeningName = document.getElementById("chest-opening-name");
  refs.revealWeaponIcon = document.getElementById("reveal-weapon-icon");
  refs.revealWeaponName = document.getElementById("reveal-weapon-name");
  refs.revealWeaponRarity = document.getElementById("reveal-weapon-rarity");
  refs.revealWeaponValue = document.getElementById("reveal-weapon-value");
  refs.revealAddBtn = document.getElementById("reveal-add-btn");
  refs.revealSellBtn = document.getElementById("reveal-sell-btn");
  refs.revealConvertBtn = document.getElementById("reveal-convert-btn");
  refs.revealOpenAgainBtn = document.getElementById("reveal-open-again-btn");
}

function formatHumanDate(value) {
  if (value === null || value === undefined || value === "") {
    return "-";
  }

  const parsed = new Date(value);
  if (Number.isNaN(parsed.getTime())) {
    return "-";
  }

  return new Intl.DateTimeFormat(undefined, {
    dateStyle: "medium",
    timeStyle: "short"
  }).format(parsed);
}

function setImageSourceWithFallback(element, sourcePath, fallbackPath) {
  if (!element) {
    return;
  }

  const safeFallback = String(fallbackPath ?? "assets/ui/v-buck-image.png");
  element.onerror = () => {
    if (element.dataset.fallbackApplied === "1") {
      return;
    }
    element.dataset.fallbackApplied = "1";
    element.src = safeFallback;
  };
  element.dataset.fallbackApplied = "0";
  element.src = String(sourcePath ?? safeFallback);
}

function formatRarityLabel(rarity) {
  const text = String(rarity ?? "common");
  return text.charAt(0).toUpperCase() + text.slice(1);
}

function rarityClass(rarity) {
  const key = String(rarity ?? "common").toLowerCase();
  return `rarity-${key}`;
}

function formatRarityPool(pool) {
  if (!Array.isArray(pool) || pool.length === 0) {
    return "N/A";
  }

  const pretty = pool.map((rarity) => formatRarityLabel(rarity));

  if (pretty.length === 1) {
    return pretty[0];
  }

  return `${pretty[0]}-${pretty[pretty.length - 1]}`;
}

function formatDistributionSummary(chestId) {
  const distribution = CHEST_RARITY_DISTRIBUTIONS[chestId] ?? {};
  const entries = Object.entries(distribution);
  if (entries.length === 0) {
    return "No drop data";
  }

  return entries
    .map(([rarity, pct]) => `${formatRarityLabel(rarity)} ${formatNumber(pct * 100)}%`)
    .join(" | ");
}

function pushToast(message, type = "info") {
  const node = document.createElement("div");
  node.className = `toast ${type}`;
  node.textContent = message;
  refs.toastContainer.appendChild(node);
  setTimeout(() => node.remove(), 3200);
}

function spawnEarnClickFeedback(amount, animationsEnabled = true) {
  if (!refs.vbClickBtn) {
    return;
  }

  const floating = document.createElement("span");
  floating.className = "click-floating-text";
  floating.textContent = `+${formatNumber(amount)} VB`;
  floating.style.left = `${45 + ((Math.random() * 20) - 10)}%`;
  refs.vbClickBtn.appendChild(floating);
  setTimeout(() => floating.remove(), animationsEnabled ? 760 : 220);

  refs.vbClickBtn.classList.remove("click-feedback-pulse");
  void refs.vbClickBtn.offsetWidth;
  refs.vbClickBtn.classList.add("click-feedback-pulse");
  setTimeout(() => refs.vbClickBtn?.classList.remove("click-feedback-pulse"), 180);

  if (!animationsEnabled) {
    return;
  }

  for (let index = 0; index < 8; index += 1) {
    const particle = document.createElement("span");
    particle.className = "click-particle";
    const angle = (Math.PI * 2 * index) / 8;
    const spreadX = Math.cos(angle) * (22 + (Math.random() * 18));
    const spreadY = Math.sin(angle) * (22 + (Math.random() * 18));
    particle.style.setProperty("--dx", `${spreadX}px`);
    particle.style.setProperty("--dy", `${spreadY}px`);
    particle.style.left = `${50 + ((Math.random() * 8) - 4)}%`;
    particle.style.top = `${48 + ((Math.random() * 8) - 4)}%`;
    refs.vbClickBtn.appendChild(particle);
    setTimeout(() => particle.remove(), 620);
  }
}

function getFocusableElements() {
  return Array.from(refs.modalBackdrop.querySelectorAll(
    "button:not([disabled]), textarea:not([disabled]), input:not([disabled]), select:not([disabled])"
  )).filter((element) => !element.classList.contains("hidden") && !element.closest(".hidden"));
}

function closeChestOverlay() {
  if (!refs.chestOverlay) {
    return;
  }

  refs.chestOverlay.classList.add("hidden");
  runtime.activeReveal = null;
  refs.chestOpeningStage?.classList.remove("hidden");
  refs.chestRevealStage?.classList.add("hidden");
}

function handleModalKeydown(event) {
  if (!refs.modalBackdrop.classList.contains("hidden")) {
    if (event.key === "Escape") {
      event.preventDefault();
      closeModal();
      return;
    }

    if (event.key !== "Tab") {
      return;
    }

    const focusables = runtime.modalFocusables;
    if (focusables.length === 0) {
      return;
    }

    const first = focusables[0];
    const last = focusables[focusables.length - 1];
    const active = document.activeElement;

    if (event.shiftKey && active === first) {
      event.preventDefault();
      last.focus();
    } else if (!event.shiftKey && active === last) {
      event.preventDefault();
      first.focus();
    }
    return;
  }

  if (event.key === "Escape" && refs.chestOverlay && !refs.chestOverlay.classList.contains("hidden")) {
    if (refs.chestRevealStage && !refs.chestRevealStage.classList.contains("hidden")) {
      closeChestOverlay();
    }
  }
}

function setModalError(errorText) {
  const text = String(errorText ?? "").trim();
  refs.modalErrorList.textContent = text;
  refs.modalErrorList.classList.toggle("hidden", text.length === 0);
}

function updateModalConfirmState() {
  if (!runtime.modalConfig) {
    return;
  }

  if (typeof runtime.modalConfig.validateInput !== "function") {
    refs.modalConfirmBtn.disabled = false;
    return;
  }

  const value = refs.modalInput.classList.contains("hidden") ? "" : refs.modalInput.value;
  const checkboxChecked = Boolean(refs.modalCheckbox?.checked);
  const validation = runtime.modalConfig.validateInput(value, { checkboxChecked });
  if (!validation || validation.ok !== false) {
    refs.modalConfirmBtn.disabled = false;
    setModalError("");
    return;
  }

  refs.modalConfirmBtn.disabled = true;
  setModalError(validation.error ?? "Invalid input.");
}

function openModal(config) {
  runtime.modalConfig = config;
  runtime.previousFocusedElement = document.activeElement;

  refs.modalTitle.textContent = config.title ?? "";
  refs.modalMessage.textContent = config.message ?? "";
  setModalError("");
  refs.modalConfirmBtn.textContent = config.confirmLabel ?? "Confirm";
  refs.modalCancelBtn.textContent = config.cancelLabel ?? "Cancel";
  refs.modalCancelBtn.classList.toggle("hidden", Boolean(config.hideCancel));
  refs.modalConfirmBtn.disabled = false;

  const isInputMode = config.mode === "input";
  refs.modalInput.classList.toggle("hidden", !isInputMode);
  refs.modalInput.value = String(config.defaultValue ?? "");
  refs.modalInput.placeholder = String(config.inputPlaceholder ?? "");

  const hasCheckbox = Boolean(config.checkbox);
  refs.modalCheckboxRow.classList.toggle("hidden", !hasCheckbox);
  refs.modalCheckbox.checked = hasCheckbox ? Boolean(config.checkbox?.checked) : false;
  refs.modalCheckboxLabel.textContent = hasCheckbox ? String(config.checkbox?.label ?? "") : "";

  refs.modalBackdrop.classList.remove("hidden");
  updateModalConfirmState();
  runtime.modalFocusables = getFocusableElements();

  if (isInputMode) {
    refs.modalInput.focus();
  } else if (runtime.modalFocusables.length > 0) {
    runtime.modalFocusables[0].focus();
  }
}

function closeModal() {
  refs.modalBackdrop.classList.add("hidden");
  refs.modalCancelBtn.classList.remove("hidden");
  refs.modalConfirmBtn.disabled = false;
  refs.modalCheckboxRow.classList.add("hidden");
  refs.modalInput.placeholder = "";
  setModalError("");
  runtime.modalConfig = null;
  runtime.modalFocusables = [];

  if (runtime.previousFocusedElement && typeof runtime.previousFocusedElement.focus === "function") {
    runtime.previousFocusedElement.focus();
  }
}

function setTab(tabId) {
  runtime.currentTab = tabId;

  for (const button of refs.tabButtons) {
    const active = button.dataset.tab === tabId;
    button.classList.toggle("active", active);
  }

  refs.panels.forEach((panel, id) => {
    panel.classList.toggle("active", id === tabId);
  });
}

function buildShopTab() {
  refs.shopItems.innerHTML = `
    <section class="shop-tab-shell">
      <div class="panel-title-row">
        <h3>Shop</h3>
        <span
          class="help-tip"
          role="button"
          tabindex="0"
          aria-label="Shop help"
          title="Chest prices use multiplicative discounts and can never drop below 50% base cost. Cooldowns are tracked per chest type."
        >?</span>
      </div>
      <header class="shop-tab-header">
        <img class="shop-tab-banner" src="assets/ui/shop-tab_ui-decoration.png" alt="Shop Banner">
      </header>
      <div class="shop-layout">
        <div id="shop-chest-grid" class="shop-chest-grid"></div>
        <aside class="shop-side-panels">
          <section class="shop-side-card">
            <h3>Your Discounts</h3>
            <div id="shop-discount-list" class="shop-discount-list"></div>
            <div class="shop-discount-summary">
              <div class="save-status-row"><span>You save</span><strong id="shop-total-savings">0%</strong></div>
              <div class="save-status-row"><span>Effective multiplier</span><strong id="shop-effective-multiplier">1.0x</strong></div>
            </div>
            <button id="shop-discount-toggle">Discount Math Details</button>
            <div id="shop-discount-details" class="shop-discount-details hidden">
              <div class="save-status-row"><span>multiplier = Pi(1 - pct)</span><strong id="shop-discount-product">1.0000</strong></div>
              <div class="save-status-row"><span>floor</span><strong id="shop-discount-floor">0.50</strong></div>
            </div>
          </section>
          <section class="shop-side-card">
            <h3>Chest Inventory</h3>
            <p class="card-meta">Open Queue: <strong id="shop-open-queue-count">0</strong></p>
            <div id="shop-owned-list" class="shop-owned-list"></div>
          </section>
          <section class="shop-side-card">
            <h3>Recent Drops</h3>
            <div id="shop-drop-log" class="shop-open-log"></div>
          </section>
        </aside>
      </div>
    </section>
  `;

  refs.shopChestGrid = refs.shopItems.querySelector("#shop-chest-grid");
  refs.shopDiscountList = refs.shopItems.querySelector("#shop-discount-list");
  refs.shopTotalSavings = refs.shopItems.querySelector("#shop-total-savings");
  refs.shopEffectiveMultiplier = refs.shopItems.querySelector("#shop-effective-multiplier");
  refs.shopDiscountToggle = refs.shopItems.querySelector("#shop-discount-toggle");
  refs.shopDiscountDetails = refs.shopItems.querySelector("#shop-discount-details");
  refs.shopDiscountProduct = refs.shopItems.querySelector("#shop-discount-product");
  refs.shopDiscountFloor = refs.shopItems.querySelector("#shop-discount-floor");
  refs.shopOwnedList = refs.shopItems.querySelector("#shop-owned-list");
  refs.shopOpenQueueCount = refs.shopItems.querySelector("#shop-open-queue-count");
  refs.shopDropLog = refs.shopItems.querySelector("#shop-drop-log");

  runtime.chestDom.clear();
  runtime.ownedChestDom.clear();

  for (const chest of CHEST_CATALOG) {
    const card = document.createElement("article");
    card.className = "shop-chest-card";

    const overlay = document.createElement("div");
    overlay.className = "shop-cooldown-overlay hidden";

    const overlayBar = document.createElement("div");
    overlayBar.className = "shop-cooldown-bar";

    const overlayText = document.createElement("div");
    overlayText.className = "shop-cooldown-text";
    overlayText.textContent = "0s";

    overlay.append(overlayBar, overlayText);

    const image = document.createElement("img");
    image.className = "shop-chest-image";
    setImageSourceWithFallback(image, chest.imagePath, "assets/chests/standard-chest.png");
    image.alt = chest.name;

    const title = document.createElement("h4");
    title.textContent = chest.name;

    const description = document.createElement("p");
    description.className = "card-meta";
    description.textContent = chest.description;

    const rarity = document.createElement("p");
    rarity.className = "card-meta";
    rarity.textContent = `Pool: ${formatRarityPool(chest.rarityPool)}`;

    const rates = document.createElement("p");
    rates.className = "card-meta";
    rates.textContent = formatDistributionSummary(chest.id);

    const baseRow = document.createElement("div");
    baseRow.className = "shop-price-row";
    baseRow.innerHTML = `
      <span>Base</span>
      <span><img src="assets/ui/v-buck-image.png" alt="VB"> <strong class="shop-base-price">0</strong></span>
    `;

    const finalRow = document.createElement("div");
    finalRow.className = "shop-price-row";
    finalRow.innerHTML = `
      <span>Price</span>
      <span><img src="assets/ui/v-buck-image.png" alt="VB"> <strong class="shop-final-price">0</strong></span>
    `;

    const ownedRow = document.createElement("div");
    ownedRow.className = "shop-owned-row";
    ownedRow.innerHTML = `Owned: <strong class="shop-owned-count">0</strong>`;

    const reason = document.createElement("p");
    reason.className = "shop-buy-reason";

    const buyButton = document.createElement("button");
    buyButton.className = "primary";
    buyButton.textContent = "Buy";
    buyButton.addEventListener("click", () => runtime.actions.buyChest(chest.id));

    card.append(overlay, image, title, description, rarity, rates, baseRow, finalRow, ownedRow, reason, buyButton);
    refs.shopChestGrid.appendChild(card);

    runtime.chestDom.set(chest.id, {
      overlay,
      overlayBar,
      overlayText,
      basePrice: baseRow.querySelector(".shop-base-price"),
      finalPrice: finalRow.querySelector(".shop-final-price"),
      ownedCount: ownedRow.querySelector(".shop-owned-count"),
      reason,
      buyButton
    });

    const inventoryRow = document.createElement("div");
    inventoryRow.className = "shop-owned-row";
    inventoryRow.innerHTML = `
      <span>${chest.name}</span>
      <strong class="shop-owned-panel-count">0</strong>
    `;

    const openButton = document.createElement("button");
    openButton.textContent = `Open ${chest.name}`;
    openButton.addEventListener("click", () => runtime.actions.openOwnedChest(chest.id));

    const rowWrap = document.createElement("div");
    rowWrap.className = "shop-owned-entry";
    rowWrap.append(inventoryRow, openButton);
    refs.shopOwnedList.appendChild(rowWrap);

    runtime.ownedChestDom.set(chest.id, {
      count: inventoryRow.querySelector(".shop-owned-panel-count"),
      openButton
    });
  }
}

function getUpgradeCategoryLabel(categoryId) {
  const found = UPGRADE_CATEGORY_META.find((category) => category.id === categoryId);
  return found?.label ?? String(categoryId ?? "Unknown");
}

function buildUpgradeTooltip(upgrade, state, ownedLevel) {
  const totals = state?.upgrades?.totals ?? {};
  const effectiveDiscountMult = Math.max(0.5, safeNumber(totals.discountMult, 1));
  const savedPct = Math.max(0, (1 - effectiveDiscountMult) * 100);
  const offlinePct = clamp(safeNumber(totals.offlineMult, 0) * 100, 0, 100);

  return [
    upgrade.name,
    `Category: ${getUpgradeCategoryLabel(upgrade.category)}`,
    `Effect: ${formatUpgradeEffectText(upgrade)}`,
    `Level: ${ownedLevel}/${upgrade.maxLevel}`,
    `Cost: ${formatNumber(upgrade.costVB)} VB`,
    `Required level: ${formatNumber(upgrade.requiredLevel)}`,
    "Current Totals:",
    `VB/click: ${formatNumber(state?.rates?.vbPerClick ?? 0)}`,
    `Discount: x${formatNumber(effectiveDiscountMult)} (${formatNumber(savedPct)}% saved)`,
    `Offline: ${formatNumber(offlinePct)}%`,
    `XP: x${formatNumber(safeNumber(totals.xpMult, 1))}`,
    `Max Bet: ${formatNumber(state?.casino?.maxBet ?? CASINO_CONFIG.baseMaxBet)} chips`
  ].join("\n");
}

function renderUpgradeCategorySelection() {
  for (const [categoryId, button] of runtime.upgradeCategoryDom.entries()) {
    button.classList.toggle("active", categoryId === runtime.upgradesActiveCategory);
  }
}

function buildUpgradeCards() {
  refs.upgradeItems.innerHTML = `
    <section class="upgrades-shell">
      <aside id="upgrade-category-nav" class="upgrade-category-nav"></aside>
      <div class="upgrades-main">
        <section class="upgrades-summary">
          <h3>Upgrade Totals</h3>
          <div class="save-status-row"><span>VB/Click</span><strong id="upgrade-summary-click">0.5 + 0 = 0.5</strong></div>
          <div class="save-status-row"><span>Shop Discount</span><strong id="upgrade-summary-discount">x1 (0% saved)</strong></div>
          <div class="save-status-row"><span>Offline Multiplier</span><strong id="upgrade-summary-offline">70%</strong></div>
          <div class="save-status-row"><span>Max Bet</span><strong id="upgrade-summary-max-bet">100k</strong></div>
          <div class="save-status-row"><span>XP Multiplier</span><strong id="upgrade-summary-xp">x1</strong></div>
          <div class="save-status-row"><span>Prestige Count</span><strong id="upgrade-summary-prestige">0</strong></div>
          <p id="upgrade-summary-prestige-lock" class="card-meta">Prestige upgrades locked (requires Prestige > 0).</p>
        </section>
        <header class="upgrades-category-header">
          <h3 id="upgrade-category-title">Money per Click</h3>
        </header>
        <div id="upgrade-cards-grid" class="upgrade-cards-grid"></div>
      </div>
    </section>
  `;

  refs.upgradeCategoryNav = refs.upgradeItems.querySelector("#upgrade-category-nav");
  refs.upgradeSummaryClick = refs.upgradeItems.querySelector("#upgrade-summary-click");
  refs.upgradeSummaryDiscount = refs.upgradeItems.querySelector("#upgrade-summary-discount");
  refs.upgradeSummaryOffline = refs.upgradeItems.querySelector("#upgrade-summary-offline");
  refs.upgradeSummaryMaxBet = refs.upgradeItems.querySelector("#upgrade-summary-max-bet");
  refs.upgradeSummaryXp = refs.upgradeItems.querySelector("#upgrade-summary-xp");
  refs.upgradeSummaryPrestige = refs.upgradeItems.querySelector("#upgrade-summary-prestige");
  refs.upgradeSummaryPrestigeLock = refs.upgradeItems.querySelector("#upgrade-summary-prestige-lock");
  refs.upgradeCategoryTitle = refs.upgradeItems.querySelector("#upgrade-category-title");
  refs.upgradeCardsGrid = refs.upgradeItems.querySelector("#upgrade-cards-grid");

  runtime.upgradeDom.clear();
  runtime.upgradeCategoryDom.clear();

  const sortedCategories = UPGRADE_CATEGORY_META.slice().sort((a, b) => a.sortIndex - b.sortIndex);
  for (const category of sortedCategories) {
    const button = document.createElement("button");
    button.type = "button";
    button.className = "upgrade-category-btn";
    button.textContent = category.label;
    button.addEventListener("click", () => {
      runtime.upgradesActiveCategory = category.id;
      renderUpgradeCategorySelection();
      if (runtime.lastRenderedState) {
        renderUpgradesTab(runtime.lastRenderedState);
      }
    });
    refs.upgradeCategoryNav.appendChild(button);
    runtime.upgradeCategoryDom.set(category.id, button);
  }

  for (const upgrade of getUpgradeCatalog()) {
    const card = document.createElement("article");
    card.className = "upgrade-card";

    const icon = document.createElement("img");
    icon.className = "upgrade-icon";
    setImageSourceWithFallback(icon, upgrade.iconPath ?? "assets/ui/v-buck-image.png", "assets/ui/v-buck-image.png");
    icon.alt = `${upgrade.name} icon`;

    const title = document.createElement("h4");
    title.textContent = upgrade.name;

    const description = document.createElement("p");
    description.className = "card-meta";
    description.textContent = upgrade.description;

    const levelText = document.createElement("p");
    levelText.className = "upgrade-level";

    const effectText = document.createElement("p");
    effectText.className = "upgrade-effect";
    effectText.textContent = formatUpgradeEffectText(upgrade);

    const costText = document.createElement("p");
    costText.className = "card-meta";

    const requiredText = document.createElement("p");
    requiredText.className = "card-meta";
    requiredText.textContent = `Required Level: ${formatNumber(upgrade.requiredLevel)}`;

    const reason = document.createElement("p");
    reason.className = "upgrade-reason hidden";

    const button = document.createElement("button");
    button.className = "primary";
    button.textContent = "Buy";
    button.addEventListener("click", () => runtime.actions.buyUpgrade(upgrade.id));

    card.append(icon, title, description, levelText, effectText, costText, requiredText, reason, button);
    refs.upgradeCardsGrid.appendChild(card);

    runtime.upgradeDom.set(upgrade.id, {
      category: upgrade.category,
      card,
      levelText,
      costText,
      requiredText,
      reason,
      button,
      upgrade
    });
  }

  renderUpgradeCategorySelection();
}

function buildAchievementCards() {
  refs.achievementItems.innerHTML = `
    <section class="achievements-shell">
      <header class="achievements-header">
        <h3>Achievements</h3>
        <div class="achievements-overall">
          <div class="achievements-overall-line">
            <strong id="achievements-overall-count">0 / 0 completed</strong>
            <span id="achievements-overall-pct">0%</span>
          </div>
          <div class="achievements-overall-bar">
            <div id="achievements-overall-fill" class="achievements-overall-fill"></div>
          </div>
        </div>
      </header>
      <div class="achievement-filters">
        <button type="button" data-achievement-filter="all" class="active">All</button>
        <button type="button" data-achievement-filter="in_progress">In Progress</button>
        <button type="button" data-achievement-filter="claimable">Claimable</button>
        <button type="button" data-achievement-filter="completed">Completed</button>
      </div>
      <div id="achievement-grid" class="achievement-grid"></div>
    </section>
  `;

  refs.achievementOverallCount = refs.achievementItems.querySelector("#achievements-overall-count");
  refs.achievementOverallPct = refs.achievementItems.querySelector("#achievements-overall-pct");
  refs.achievementOverallFill = refs.achievementItems.querySelector("#achievements-overall-fill");
  refs.achievementGrid = refs.achievementItems.querySelector("#achievement-grid");
  refs.achievementFilterButtons = Array.from(refs.achievementItems.querySelectorAll("[data-achievement-filter]"));

  runtime.achievementFilter = "all";
  for (const button of refs.achievementFilterButtons) {
    button.addEventListener("click", () => {
      runtime.achievementFilter = button.dataset.achievementFilter ?? "all";
      for (const btn of refs.achievementFilterButtons) {
        btn.classList.toggle("active", btn === button);
      }
      if (runtime.lastRenderedState) {
        renderAchievementsTab(runtime.lastRenderedState);
      }
    });
  }
}

function toRarityTitle(rarity) {
  const text = String(rarity ?? "common").toLowerCase();
  return text.charAt(0).toUpperCase() + text.slice(1);
}

function updateBulkRarityButtonLabel() {
  if (!refs.inventoryBulkRarity || !refs.inventoryBulkRarityBtn) {
    return;
  }
  refs.inventoryBulkRarityBtn.textContent = `Sell All ${toRarityTitle(refs.inventoryBulkRarity.value)}`;
}

function getSlotSymbolMeta(symbolId) {
  return SLOT_SYMBOLS.find((symbol) => symbol.id === symbolId) ?? SLOT_SYMBOLS.find((symbol) => symbol.id === "no_match");
}

function setCasinoGameTab(gameId) {
  const target = ["coinflip", "slots", "jackpot"].includes(gameId) ? gameId : "coinflip";
  runtime.casinoActiveGame = target;

  for (const button of refs.casinoGameTabs) {
    button.classList.toggle("active", button.dataset.casinoTab === target);
  }

  refs.casinoGamePanels.forEach((panel, id) => {
    if (!panel) {
      return;
    }
    panel.classList.toggle("active", id === target);
  });
}

function renderSlotsTable() {
  if (!refs.casinoSlotsTable) {
    return;
  }

  const rows = [];
  rows.push(`
    <div class="casino-slots-row">
      <strong>Symbol</strong><strong>Probability</strong><strong>Base X</strong><strong>Effective X</strong>
    </div>
  `);
  for (const symbol of SLOT_SYMBOLS) {
    const baseMultiplier = Number.isFinite(symbol.payoutMultiplier)
      ? symbol.payoutMultiplier.toFixed(2)
      : "0.00";
    const effectiveMultiplier = Number.isFinite(symbol.effectivePayoutMultiplier)
      ? symbol.effectivePayoutMultiplier.toFixed(2)
      : "0.00";
    rows.push(`
      <div class="casino-slots-row">
        <span>${symbol.symbol} ${symbol.name}</span>
        <span>${formatNumber(symbol.probability * 100)}%</span>
        <span>${baseMultiplier}x</span>
        <span>${effectiveMultiplier}x</span>
      </div>
    `);
  }

  rows.push(`
    <div class="casino-slots-row">
      <span>RTP Scale</span>
      <span>-</span>
      <span>-</span>
      <span>${formatNumber(SLOT_RTP_SCALE)}x</span>
    </div>
  `);

  refs.casinoSlotsTable.innerHTML = rows.join("");
}

function clearSlotsAnimation() {
  if (!runtime.slotsSpinTimer) {
    return;
  }

  if (runtime.slotsSpinTimer.intervalId) {
    clearInterval(runtime.slotsSpinTimer.intervalId);
  }
  if (runtime.slotsSpinTimer.timeoutId) {
    clearTimeout(runtime.slotsSpinTimer.timeoutId);
  }
  runtime.slotsSpinTimer = null;

  for (const reel of refs.casinoReels) {
    reel?.classList.remove("spinning");
  }
}

function renderReelsBySymbolIds(symbolIds) {
  const safeIds = Array.isArray(symbolIds) ? symbolIds : [];
  for (let index = 0; index < refs.casinoReels.length; index += 1) {
    const reel = refs.casinoReels[index];
    if (!reel) {
      continue;
    }
    const meta = getSlotSymbolMeta(safeIds[index]);
    reel.textContent = meta?.symbol ?? "❓";
    reel.title = meta?.name ?? "Unknown";
  }
}

function animateSlotsReels(payload) {
  const reels = Array.isArray(payload?.reels) ? payload.reels : ["no_match", "no_match", "no_match"];
  runtime.slotFinalReels = reels;

  clearSlotsAnimation();
  if (!payload?.animationsEnabled) {
    renderReelsBySymbolIds(reels);
    return;
  }

  const symbols = SLOT_SYMBOLS.map((symbol) => symbol.id);
  for (const reel of refs.casinoReels) {
    reel?.classList.add("spinning");
  }

  const intervalId = setInterval(() => {
    const cycle = [
      symbols[Math.floor(Math.random() * symbols.length)],
      symbols[Math.floor(Math.random() * symbols.length)],
      symbols[Math.floor(Math.random() * symbols.length)]
    ];
    renderReelsBySymbolIds(cycle);
  }, 80);

  const timeoutId = setTimeout(() => {
    clearSlotsAnimation();
    renderReelsBySymbolIds(reels);
  }, 700);

  runtime.slotsSpinTimer = { intervalId, timeoutId };
}

function renderCasinoLog(state) {
  const entries = Array.isArray(state.casino?.log) ? state.casino.log.slice(0, 30) : [];
  if (!refs.casinoLogList) {
    return;
  }

  if (entries.length === 0) {
    refs.casinoLogList.innerHTML = `<p class="card-meta">No casino events yet.</p>`;
    return;
  }

  refs.casinoLogList.innerHTML = entries.map((entry) => `
    <div class="casino-log-entry">
      <strong>${toRarityTitle(entry.game)}</strong>
      <span>${formatClockTime(entry.ts)} | Bet: ${formatNumber(entry.bet)}</span>
      <span>${entry.result}</span>
      <span>Delta: ${entry.deltaChips >= 0 ? "+" : ""}${formatNumber(entry.deltaChips)} chips</span>
    </div>
  `).join("");
}

function renderJackpotWheelSegments(participants, winnerId = "", spinning = false) {
  if (!refs.casinoJackpotWheel) {
    return;
  }

  if (!Array.isArray(participants) || participants.length === 0) {
    refs.casinoJackpotWheel.innerHTML = `<p class="card-meta">No active wheel.</p>`;
    refs.casinoJackpotWheel.classList.remove("casino-wheel-spinning");
    return;
  }

  const total = participants.reduce((sum, participant) => sum + Math.max(0, safeNumber(participant.entryChips, 0)), 0);
  if (total <= 0) {
    refs.casinoJackpotWheel.innerHTML = `<p class="card-meta">Wheel unavailable.</p>`;
    refs.casinoJackpotWheel.classList.remove("casino-wheel-spinning");
    return;
  }

  const palette = ["#22d3ee", "#60a5fa", "#34d399", "#f59e0b", "#a855f7", "#f97316", "#f43f5e", "#84cc16", "#eab308", "#38bdf8"];
  const segments = participants.map((participant, index) => {
    const chance = Math.max(0, safeNumber(participant.entryChips, 0)) / total;
    const widthPercent = Math.max(1, chance * 100);
    const isWinner = participant.id === winnerId;
    return `
      <div class="casino-wheel-segment ${isWinner ? "is-winner" : ""}" style="width:${widthPercent}%; background:${palette[index % palette.length]}" title="${participant.name}: ${formatNumber(chance * 100)}%"></div>
    `;
  }).join("");

  refs.casinoJackpotWheel.innerHTML = segments;
  refs.casinoJackpotWheel.classList.toggle("casino-wheel-spinning", Boolean(spinning));
}

function renderJackpotLobby(state) {
  const lobby = state.casino?.jackpot?.currentLobby;
  const lastRound = state.casino?.jackpot?.lastRound;
  const participants = Array.isArray(lobby?.participants)
    ? lobby.participants
    : Array.isArray(lastRound?.participants)
      ? lastRound.participants
      : [];

  if (!participants.length) {
    refs.casinoJackpotLobby.innerHTML = `<p class="card-meta">No active jackpot lobby.</p>`;
    renderJackpotWheelSegments([], "", false);
    return;
  }

  const total = participants.reduce((sum, participant) => sum + Math.max(0, safeNumber(participant.entryChips, 0)), 0);
  refs.casinoJackpotLobby.innerHTML = participants.map((participant) => {
    const chance = total > 0 ? (Math.max(0, safeNumber(participant.entryChips, 0)) / total) : 0;
    return `
      <div class="casino-jackpot-row">
        <span>${participant.name}</span>
        <span>${formatNumber(participant.entryChips)} chips</span>
        <strong>${formatNumber(chance * 100)}%</strong>
      </div>
    `;
  }).join("");

  if (runtime.jackpotSpinTimer) {
    return;
  }

  const winnerId = lastRound?.winnerId ?? "";
  renderJackpotWheelSegments(participants, winnerId, false);
}

function renderCasino(state) {
  refs.casinoChips.textContent = formatNumber(state.currencies.chips);
  refs.casinoMaxBet.textContent = formatNumber(state.casino.maxBet);
  const latestCasinoLog = Array.isArray(state.casino.log) ? state.casino.log[0] : null;
  if (runtime.lastCasinoResult === "-" && latestCasinoLog) {
    const delta = safeNumber(latestCasinoLog.deltaChips, 0);
    runtime.lastCasinoResult = `${toRarityTitle(latestCasinoLog.game)} ${latestCasinoLog.result} (${delta >= 0 ? "+" : ""}${formatNumber(delta)} chips)`;
  }
  refs.casinoLastResult.textContent = runtime.lastCasinoResult;

  const selected = state.inventory.selected && typeof state.inventory.selected === "object"
    ? state.inventory.selected
    : {};
  let activeSelectedCount = 0;
  for (const item of state.inventory.items) {
    if (!selected[item.uid]) {
      continue;
    }
    if (item.sold || item.convertedToChips) {
      continue;
    }
    activeSelectedCount += 1;
  }

  refs.casinoConvertSelectedMeta.textContent = `${activeSelectedCount} selected`;
  refs.casinoConvertSelectedBtn.disabled = activeSelectedCount <= 0;
  refs.casinoConvertSelectedBtn.title = activeSelectedCount <= 0
    ? "Select active items in Inventory tab first."
    : "Convert selected active inventory items into chips.";

  refs.casinoCoinflipLastResult.textContent = state.casino.coinflip.lastResult ?? "-";
  refs.casinoCoinflipStreak.textContent = String(Math.max(0, safeNumber(state.casino.coinflip.streak, 0)));
  refs.casinoCoinflipLastBet.textContent = formatNumber(state.casino.coinflip.lastBet ?? 0);
  refs.casinoCoinflipHeadsBtn.classList.toggle("active", runtime.coinflipChoice === "heads");
  refs.casinoCoinflipTailsBtn.classList.toggle("active", runtime.coinflipChoice === "tails");
  refs.casinoCoinflipBet.max = String(Math.floor(state.casino.maxBet));

  refs.casinoSlotsBet.max = String(Math.floor(state.casino.maxBet));
  refs.casinoSlotsMaxBtn.dataset.maxBet = String(Math.floor(state.casino.maxBet));
  refs.casinoSlotsAutoBtn.textContent = state.casino.slots.autoSpinOn ? "Auto-spin Running" : "Auto-spin";
  refs.casinoSlotsStopBtn.disabled = !state.casino.slots.autoSpinOn;
  refs.casinoSlotsLastSymbol.textContent = getSlotSymbolMeta(state.casino.slots.lastSymbol)?.name ?? "-";
  refs.casinoSlotsLastWin.textContent = `${formatNumber(state.casino.slots.lastWin ?? 0)} chips`;
  if (!runtime.slotsSpinTimer) {
    const reels = state.casino.slots.lastSpin?.reels ?? runtime.slotFinalReels;
    renderReelsBySymbolIds(reels);
  }

  refs.casinoSlotsTable.classList.toggle("hidden", !runtime.slotsTableExpanded);
  refs.casinoSlotsTableToggle.textContent = runtime.slotsTableExpanded ? "Hide Payout Table" : "Show Payout Table";

  refs.casinoJackpotEntry.max = String(Math.floor(state.casino.maxBet));
  const lobbyParticipants = Array.isArray(state.casino.jackpot.currentLobby?.participants)
    ? state.casino.jackpot.currentLobby.participants
    : [];
  const playerInLobby = lobbyParticipants.some((participant) => participant?.isPlayer);
  refs.casinoJackpotStartBtn.disabled = !playerInLobby;
  refs.casinoJackpotLastWinner.textContent = state.casino.jackpot.lastWinner ?? "-";
  refs.casinoJackpotTotalPot.textContent = `${formatNumber(state.casino.jackpot.lastRound?.totalPot ?? 0)} chips`;
  refs.casinoJackpotPlayerNet.textContent = `${formatNumber(state.casino.jackpot.lastRound?.playerNet ?? 0)} chips`;
  renderJackpotLobby(state);

  renderCasinoLog(state);
}

function renderInventory(state) {
  const view = buildInventoryView(state, runtime.inventorySearchQuery);
  runtime.lastVisibleInventoryUids = view.visibleItems.map((item) => item.uid);

  if (state.inventory.page !== view.page) {
    runtime.actions.setInventoryPage(view.page);
    return;
  }

  refs.inventoryTotalItems.textContent = formatNumber(view.header.totalItems);
  refs.inventoryUnsoldItems.textContent = formatNumber(view.header.unsoldItems);
  refs.inventoryTotalValue.textContent = `${formatNumber(view.header.totalInventoryValueVB)} VB`;
  refs.inventorySaleValue.textContent = `${formatNumber(view.header.totalPotentialSaleValueVB)} VB`;

  refs.inventorySort.value = state.inventory.sort;
  refs.inventoryDirectionBtn.textContent = state.inventory.ascending ? "Ascending" : "Descending";
  refs.inventoryMultiToggle.checked = Boolean(state.inventory.multiSelectEnabled);
  if (document.activeElement !== refs.inventorySearch) {
    refs.inventorySearch.value = runtime.inventorySearchQuery;
  }

  refs.inventorySelectedSummary.classList.toggle("hidden", !state.inventory.multiSelectEnabled);
  refs.inventorySelectAllPageBtn.disabled = !state.inventory.multiSelectEnabled || view.visibleItems.length === 0;
  refs.inventoryClearSelectionBtn.disabled = Object.keys(view.selectedMap).length === 0;

  refs.inventorySelectedCount.textContent = formatNumber(view.selectedSummary.selectedCount);
  refs.inventorySelectedBase.textContent = `${formatNumber(view.selectedSummary.selectedBaseValueVB)} VB`;
  refs.inventorySelectedSell.textContent = `${formatNumber(view.selectedSummary.selectedSellValueVB)} VB`;
  refs.inventorySelectedChips.textContent = `${formatNumber(view.selectedSummary.selectedChipValue)} Chips`;

  refs.inventoryBulkSummary.textContent = runtime.lastInventoryBulkSummary;
  updateBulkRarityButtonLabel();

  refs.inventoryList.innerHTML = "";
  const showEmpty = view.totalFilteredItems === 0;
  refs.inventoryEmpty.classList.toggle("hidden", !showEmpty);

  if (!showEmpty) {
    for (const item of view.visibleItems) {
      const baseValue = toFiniteNumber(item.baseValueVB ?? item.value, 0);
      const sellValue = baseValue * 0.75;
      const isInactive = Boolean(item.sold || item.convertedToChips);
      const inactiveLabel = item.sold ? "SOLD" : item.convertedToChips ? "CHIPS" : "";

      const card = document.createElement("article");
      card.className = `inventory-item rarity-border-${String(item.rarity ?? "common").toLowerCase()}${isInactive ? " is-inactive" : ""}`;

      if (isInactive) {
        const ribbon = document.createElement("span");
        ribbon.className = `inventory-ribbon ${item.sold ? "sold" : "chips"}`;
        ribbon.textContent = inactiveLabel;
        card.appendChild(ribbon);
      }

      if (state.inventory.multiSelectEnabled) {
        const checkboxWrap = document.createElement("label");
        checkboxWrap.className = "inventory-select-checkbox";

        const checkbox = document.createElement("input");
        checkbox.type = "checkbox";
        checkbox.checked = view.selectedMap[item.uid] === true;
        checkbox.addEventListener("change", () => {
          runtime.actions.setInventoryItemSelected(item.uid, checkbox.checked);
        });

        checkboxWrap.append(checkbox, document.createTextNode("Select"));
        card.appendChild(checkboxWrap);
      }

      const image = document.createElement("img");
      setImageSourceWithFallback(
        image,
        item.iconPath ?? item.icon ?? "assets/ui/v-buck-image.png",
        "assets/ui/v-buck-image.png"
      );
      image.alt = item.name ?? "Weapon";

      const name = document.createElement("strong");
      name.textContent = item.name ?? "Unknown Weapon";

      const rarity = document.createElement("div");
      rarity.className = `rarity-badge ${rarityClass(item.rarity)}`;
      rarity.textContent = toRarityTitle(item.rarity);

      const value = document.createElement("div");
      value.className = "card-meta";
      value.textContent = `Base Value: ${formatNumber(baseValue)} VB`;

      const meta = document.createElement("div");
      meta.className = "inventory-meta";

      const weaponIdLine = document.createElement("span");
      weaponIdLine.textContent = `Weapon ID: ${item.weaponId}`;
      const uidLine = document.createElement("span");
      uidLine.textContent = `UID: ${item.uid}`;
      const sourceLine = document.createElement("span");
      sourceLine.textContent = `Source: ${item.sourceChestId}`;
      const acquiredLine = document.createElement("span");
      acquiredLine.textContent = `Acquired: ${formatHumanDate(item.createdAtMs)}`;
      meta.append(weaponIdLine, uidLine, sourceLine, acquiredLine);

      const stateLine = document.createElement("div");
      stateLine.className = "card-meta";
      if (item.sold) {
        stateLine.textContent = `Sold for ${formatNumber(item.soldForVB ?? 0)} VB`;
      } else if (item.convertedToChips) {
        stateLine.textContent = `Converted to ${formatNumber(item.convertedChipValue ?? 0)} Chips`;
      } else {
        stateLine.textContent = "Active";
      }

      const actions = document.createElement("div");
      actions.className = "inventory-card-actions";

      const sellBtn = document.createElement("button");
      sellBtn.textContent = `Sell (+${formatNumber(sellValue)} VB)`;
      sellBtn.disabled = isInactive;
      sellBtn.addEventListener("click", () => runtime.actions.sellInventoryItem(item.uid));

      const convertBtn = document.createElement("button");
      convertBtn.textContent = `Convert (+${formatNumber(baseValue)} Chips)`;
      convertBtn.disabled = isInactive;
      convertBtn.addEventListener("click", () => runtime.actions.convertInventoryItem(item.uid));

      actions.append(sellBtn, convertBtn);
      card.append(image, name, rarity, value, meta, stateLine, actions);
      refs.inventoryList.appendChild(card);
    }
  }

  refs.inventoryPageLabel.textContent = `Page ${view.page} / ${view.pageCount}`;
  refs.inventoryPrevBtn.disabled = view.page <= 1;
  refs.inventoryNextBtn.disabled = view.page >= view.pageCount;

  refs.inventoryJumpInput.min = "1";
  refs.inventoryJumpInput.max = String(view.pageCount);
  if (document.activeElement !== refs.inventoryJumpInput) {
    refs.inventoryJumpInput.value = String(view.page);
  }
}

function renderRecentDrops(state) {
  if (!refs.shopDropLog) {
    return;
  }

  const drops = Array.isArray(state.inventory.recentDrops)
    ? state.inventory.recentDrops.slice(0, 20)
    : [];

  if (drops.length === 0) {
    refs.shopDropLog.innerHTML = `<p class="card-meta">No drops yet.</p>`;
    return;
  }

  const rows = drops.map((drop) => {
    const timestamp = formatHumanDate(drop.timestampMs);
    const chestName = drop.chestName ?? drop.chestId;
    const rarity = formatRarityLabel(drop.rarity);
    const value = formatNumber(drop.baseValueVB);
    return `
      <div class="shop-drop-entry">
        <div class="shop-drop-main">
          <span>${timestamp}</span>
          <span>${chestName}</span>
          <span class="rarity-badge ${rarityClass(drop.rarity)}">${rarity}</span>
          <span>${drop.weaponName}</span>
        </div>
        <strong>${value} VB</strong>
      </div>
    `;
  });

  refs.shopDropLog.innerHTML = rows.join("");
}

function renderDiscountPanel(state) {
  const discounts = Array.isArray(state.shop.discounts) ? state.shop.discounts : [];

  if (discounts.length === 0) {
    refs.shopDiscountList.innerHTML = `<p class="card-meta">No active discounts.</p>`;
  } else {
    refs.shopDiscountList.innerHTML = discounts.map((discount) => {
      const pct = Math.max(0, safeNumber(discount.pct ?? discount.percent, 0));
      return `
        <div class="shop-discount-row">
          <span>${discount.id}</span>
          <strong>${formatNumber(pct * 100)}%</strong>
        </div>
      `;
    }).join("");
  }

  const details = createDiscountMathDetails(state);
  refs.shopTotalSavings.textContent = `${formatNumber(details.totalDiscountPct * 100)}%`;
  refs.shopEffectiveMultiplier.textContent = `${formatNumber(details.effectiveMultiplier)}x`;
  refs.shopDiscountProduct.textContent = formatNumber(details.rawMultiplier);
  refs.shopDiscountFloor.textContent = formatNumber(details.floor);
}

function renderChestCards(state) {
  const nowMs = Date.now();

  for (const chest of CHEST_CATALOG) {
    const entry = runtime.chestDom.get(chest.id);
    const ownedEntry = runtime.ownedChestDom.get(chest.id);
    if (!entry || !ownedEntry) {
      continue;
    }

    const pricing = computeChestPricingDetails(state, chest.id);
    const owned = getOwnedChestCount(state, chest.id);
    const isOpening = runtime.openingChests.has(chest.id);
    const remainingMs = getChestCooldownRemainingMs(state, chest.id, nowMs);
    const remainingSeconds = getChestCooldownRemainingSeconds(state, chest.id, nowMs);
    const cooldownRatio = chest.cooldownSeconds <= 0
      ? 0
      : remainingMs / (chest.cooldownSeconds * 1000);

    entry.basePrice.textContent = formatNumber(pricing.basePriceVB);
    entry.finalPrice.textContent = formatNumber(pricing.discountedPriceVB);
    entry.ownedCount.textContent = String(owned);

    ownedEntry.count.textContent = String(owned);

    if (isOpening) {
      ownedEntry.openButton.disabled = true;
      ownedEntry.openButton.textContent = "Opening...";
    } else {
      ownedEntry.openButton.disabled = owned <= 0;
      ownedEntry.openButton.textContent = owned > 0 ? `Open ${chest.name}` : `Open ${chest.name} (0)`;
    }

    if (remainingMs > 0) {
      entry.overlay.classList.remove("hidden");
      entry.overlayBar.style.width = `${Math.max(0, Math.min(100, cooldownRatio * 100))}%`;
      entry.overlayText.textContent = `${remainingSeconds}s`;
      entry.buyButton.disabled = true;
      entry.buyButton.textContent = `Cooldown: ${remainingSeconds}s`;
      entry.reason.textContent = `Cooldown: ${remainingSeconds}s`;
    } else if (state.currencies.vb < pricing.discountedPriceVB) {
      entry.overlay.classList.add("hidden");
      entry.overlayBar.style.width = "0%";
      entry.buyButton.disabled = true;
      entry.buyButton.textContent = "Not enough VB";
      entry.reason.textContent = "Not enough VB";
    } else {
      entry.overlay.classList.add("hidden");
      entry.overlayBar.style.width = "0%";
      entry.buyButton.disabled = false;
      entry.buyButton.textContent = "Buy Chest";
      entry.reason.textContent = "";
    }
  }
}

function renderShopTab(state) {
  renderChestCards(state);
  renderDiscountPanel(state);
  refs.shopOpenQueueCount.textContent = String(Array.isArray(state.inventory.openQueue) ? state.inventory.openQueue.length : 0);
  renderRecentDrops(state);
}

function renderUpgradesTab(state) {
  if (!refs.upgradeCardsGrid) {
    return;
  }

  const totals = state.upgrades?.totals ?? {};
  const clickAdd = Math.max(0, safeNumber(totals.clickAdd, 0));
  const currentClick = Math.max(0, safeNumber(state.rates?.vbPerClick, 0));
  const rawDiscountMult = Math.max(0, safeNumber(totals.discountMult, 1));
  const effectiveDiscountMult = Math.max(0.5, rawDiscountMult);
  const savedPct = Math.max(0, (1 - effectiveDiscountMult) * 100);
  const offlinePct = clamp(safeNumber(totals.offlineMult, 0) * 100, 0, 100);
  const maxBet = Math.max(1, Math.floor(safeNumber(state.casino?.maxBet, CASINO_CONFIG.baseMaxBet)));
  const xpMult = Math.max(0, safeNumber(totals.xpMult, 1));
  const prestigeCount = Math.max(0, Math.floor(safeNumber(state.prestige?.count, 0)));
  const prestigeUnlocked = prestigeCount > 0;

  refs.upgradeSummaryClick.textContent = `${formatNumber(0.5)} + ${formatNumber(clickAdd)} = ${formatNumber(currentClick)}`;
  refs.upgradeSummaryDiscount.textContent = `x${formatNumber(effectiveDiscountMult)} (${formatNumber(savedPct)}% saved)`;
  refs.upgradeSummaryOffline.textContent = `${formatNumber(offlinePct)}%`;
  refs.upgradeSummaryMaxBet.textContent = `${formatNumber(maxBet)} chips`;
  refs.upgradeSummaryXp.textContent = `x${formatNumber(xpMult)}`;
  refs.upgradeSummaryPrestige.textContent = String(prestigeCount);
  refs.upgradeSummaryPrestigeLock.textContent = prestigeUnlocked
    ? "Prestige upgrades unlocked."
    : "Prestige upgrades locked (requires Prestige > 0).";

  const activeLabel = getUpgradeCategoryLabel(runtime.upgradesActiveCategory);
  refs.upgradeCategoryTitle.textContent = activeLabel;
  renderUpgradeCategorySelection();

  for (const entry of runtime.upgradeDom.values()) {
    const upgrade = entry.upgrade;
    const ownedLevel = getOwnedUpgradeLevel(state, upgrade.id);
    const reason = getUpgradeFailureReason(state, upgrade);
    const isActiveCategory = upgrade.category === runtime.upgradesActiveCategory;
    const isMaxed = ownedLevel >= upgrade.maxLevel;

    entry.card.classList.toggle("hidden", !isActiveCategory);
    entry.card.classList.toggle("is-locked", reason === "Requires Prestige");
    entry.card.classList.toggle("is-maxed", isMaxed);
    entry.card.title = buildUpgradeTooltip(upgrade, state, ownedLevel);

    entry.levelText.textContent = upgrade.maxLevel === 1
      ? (ownedLevel >= 1 ? "Owned" : "Not owned")
      : `Level ${ownedLevel}/${upgrade.maxLevel}`;
    entry.costText.textContent = `Cost: ${formatNumber(upgrade.costVB)} VB`;

    entry.button.textContent = isMaxed ? "Maxed" : "Buy";
    entry.button.disabled = reason.length > 0;

    if (reason.length > 0) {
      entry.reason.textContent = reason;
      entry.reason.classList.remove("hidden");
    } else {
      entry.reason.textContent = "";
      entry.reason.classList.add("hidden");
    }
  }
}

function getAchievementStatus(state, achievement) {
  const progress = computeAchievementProgress(state, achievement.id);
  const claimed = isAchievementClaimed(state, achievement.id);
  if (claimed) {
    return { key: "completed", label: "Completed (Claimed)", progress };
  }
  if (progress.complete) {
    return { key: "claimable", label: "Claimable", progress };
  }
  return { key: "in_progress", label: "In Progress", progress };
}

function achievementStatusRank(statusKey) {
  if (statusKey === "claimable") return 0;
  if (statusKey === "in_progress") return 1;
  return 2;
}

function achievementPassesFilter(statusKey) {
  if (runtime.achievementFilter === "all") {
    return true;
  }
  return statusKey === runtime.achievementFilter;
}

function formatAchievementRewardText(achievement) {
  const reward = achievement.reward ?? {};
  const parts = [];
  const vbReward = Math.max(0, safeNumber(reward.vb, 0));
  const chipsReward = Math.max(0, safeNumber(reward.chips, 0));
  if (vbReward > 0) {
    parts.push(`+${formatNumber(vbReward)} VB`);
  }
  if (chipsReward > 0) {
    parts.push(`+${formatNumber(chipsReward)} Chips`);
  }

  const bonuses = getAchievementBonusDescriptions(achievement);
  if (bonuses.length > 0) {
    parts.push(...bonuses);
  }

  return parts.join(" | ");
}

function buildAchievementDetailsMessage(state, achievement, status, progress) {
  const reward = achievement.reward ?? {};
  const bonusDescriptions = getAchievementBonusDescriptions(achievement);
  const bonusHowText = bonusDescriptions.length > 0
    ? bonusDescriptions.map((description) => `- ${description}`).join("\n")
    : "- No permanent gameplay modifier";

  return [
    `Requirement: ${achievement.description}`,
    `Progress: ${formatNumber(progress.current)} / ${formatNumber(progress.target)}`,
    `Category: ${achievement.category}`,
    `Status: ${status.label}`,
    "",
    "Reward:",
    `- VB: +${formatNumber(safeNumber(reward.vb, 0))}`,
    `- Chips: +${formatNumber(safeNumber(reward.chips, 0))}`,
    "",
    "How this bonus applies:",
    bonusHowText
  ].join("\n");
}

function renderAchievementsTab(state) {
  if (!refs.achievementGrid) {
    return;
  }

  const catalog = getAchievementCatalog();
  const rows = catalog.map((achievement) => {
    const status = getAchievementStatus(state, achievement);
    return {
      achievement,
      status,
      progress: status.progress
    };
  });

  const completedCount = rows.filter((row) => row.status.key === "completed").length;
  refs.achievementOverallCount.textContent = `${formatNumber(completedCount)} / ${formatNumber(rows.length)} completed`;
  const completionRatio = rows.length <= 0 ? 0 : completedCount / rows.length;
  if (refs.achievementOverallPct) {
    refs.achievementOverallPct.textContent = `${formatNumber(completionRatio * 100)}%`;
  }
  refs.achievementOverallFill.style.width = `${Math.round(clamp(completionRatio, 0, 1) * 100)}%`;

  const filtered = rows
    .filter((row) => achievementPassesFilter(row.status.key))
    .sort((left, right) => {
      const statusDiff = achievementStatusRank(left.status.key) - achievementStatusRank(right.status.key);
      if (statusDiff !== 0) {
        return statusDiff;
      }
      if (left.status.key === "in_progress" && right.status.key === "in_progress") {
        if (right.progress.ratio !== left.progress.ratio) {
          return right.progress.ratio - left.progress.ratio;
        }
      }
      return left.achievement.name.localeCompare(right.achievement.name);
    });

  refs.achievementGrid.innerHTML = "";
  if (filtered.length === 0) {
    refs.achievementGrid.innerHTML = `<p class="card-meta">No achievements in this filter.</p>`;
    return;
  }

  for (const row of filtered) {
    const achievement = row.achievement;
    const status = row.status;
    const progress = row.progress;
    const progressPercent = Math.round(progress.ratio * 100);

    const card = document.createElement("article");
    card.className = `achievement-card achievement-${status.key}`;

    const header = document.createElement("div");
    header.className = "achievement-card-header";
    header.innerHTML = `
      <h4>${achievement.name}</h4>
      <span class="achievement-status-badge ${status.key}">${status.label}</span>
    `;

    const description = document.createElement("p");
    description.className = "card-meta";
    description.textContent = achievement.description;

    const progressText = document.createElement("p");
    progressText.className = "achievement-progress-text";
    progressText.textContent = `${formatNumber(progress.current)} / ${formatNumber(progress.target)}`;

    const progressBar = document.createElement("div");
    progressBar.className = "achievement-progress-bar";
    progressBar.innerHTML = `<div class="achievement-progress-fill" style="width:${progressPercent}%"></div>`;

    const rewardText = document.createElement("p");
    rewardText.className = "card-meta";
    rewardText.textContent = `Reward: ${formatAchievementRewardText(achievement)}`;

    const claimButton = document.createElement("button");
    claimButton.className = "primary";
    claimButton.textContent = status.key === "completed" ? "Claimed" : status.key === "claimable" ? "Claim" : "Locked";
    claimButton.disabled = status.key !== "claimable";
    claimButton.addEventListener("click", (event) => {
      event.stopPropagation();
      runtime.actions.claimAchievement(achievement.id);
    });

    card.addEventListener("click", () => {
      emit("modal:message", {
        title: achievement.name,
        message: buildAchievementDetailsMessage(state, achievement, status, progress),
        confirmLabel: "Close"
      });
    });

    card.append(header, description, progressText, progressBar, rewardText, claimButton);
    refs.achievementGrid.appendChild(card);
  }
}

function showOpeningOverlay(payload) {
  if (!refs.chestOverlay) {
    return;
  }

  refs.chestOverlay.classList.remove("hidden");
  refs.chestOpeningStage.classList.remove("hidden");
  refs.chestRevealStage.classList.add("hidden");
  refs.chestOpeningTitle.textContent = "Opening...";
  refs.chestOpeningName.textContent = payload?.chestName ?? "Chest";
  setImageSourceWithFallback(
    refs.chestOpeningImage,
    payload?.chestImagePath ?? "assets/chests/standard-chest.png",
    "assets/chests/standard-chest.png"
  );
  refs.chestOpeningImage.alt = payload?.chestName ?? "Chest";
  refs.chestOpeningImage.classList.remove("is-opening");
  void refs.chestOpeningImage.offsetWidth;
  refs.chestOpeningImage.classList.add("is-opening");
}

function showRevealOverlay(payload) {
  if (!refs.chestOverlay) {
    return;
  }

  runtime.activeReveal = payload;

  refs.chestOverlay.classList.remove("hidden");
  refs.chestOpeningStage.classList.add("hidden");
  refs.chestRevealStage.classList.remove("hidden");

  setImageSourceWithFallback(
    refs.revealWeaponIcon,
    payload?.item?.iconPath ?? payload?.item?.icon ?? "assets/ui/v-buck-image.png",
    "assets/ui/v-buck-image.png"
  );
  refs.revealWeaponIcon.alt = payload?.weaponName ?? "Weapon";
  refs.revealWeaponName.textContent = payload?.weaponName ?? "Unknown Weapon";
  refs.revealWeaponRarity.textContent = formatRarityLabel(payload?.rarity ?? "common");
  refs.revealWeaponRarity.className = `rarity-badge ${rarityClass(payload?.rarity)}`;
  refs.revealWeaponValue.textContent = `${formatNumber(payload?.baseValueVB ?? 0)} VB`;

  const canOpenAgain = Boolean(payload?.canOpenAgain);
  refs.revealOpenAgainBtn.classList.toggle("hidden", !canOpenAgain);
  refs.revealOpenAgainBtn.disabled = !canOpenAgain;
}

function openImportSaveModal(prefillText = "") {
  openModal({
    mode: "input",
    title: "Import Save",
    message: "Paste JSON save data.",
    defaultValue: String(prefillText ?? ""),
    confirmLabel: "Import",
    cancelLabel: "Cancel",
    checkbox: {
      label: "Backup current save before import",
      checked: true
    },
    validateInput: (value) => {
      const hasText = String(value ?? "").trim().length > 0;
      return hasText
        ? { ok: true }
        : { ok: false, error: "Paste save JSON before importing." };
    },
    onConfirm: (inputText, meta = {}) => runtime.actions.importSave(inputText, {
      backupCurrent: Boolean(meta.checkboxChecked)
    })
  });
}

function bindEvents() {
  refs.continueBtn.addEventListener("click", () => runtime.actions.continueGame());
  refs.newGameBtn.addEventListener("click", () => runtime.actions.requestNewGameConfirmation());
  refs.importSaveBtn.addEventListener("click", () => openImportSaveModal());
  refs.exportSaveBtn.addEventListener("click", () => runtime.actions.exportSave());
  refs.resetSaveBtn.addEventListener("click", () => runtime.actions.requestResetSaveConfirmation());
  refs.startSettingsBtn.addEventListener("click", () => runtime.actions.openSettingsShortcut());

  refs.offlineCollectBtn.addEventListener("click", () => runtime.actions.collectOfflineEarnings());
  refs.offlineDismissBtn.addEventListener("click", () => runtime.actions.dismissOfflineEarnings());

  for (const button of refs.tabButtons) {
    button.addEventListener("click", () => {
      const targetTab = button.dataset.tab;
      setTab(targetTab);
      runtime.actions.setActiveTab(targetTab);
    });
  }

  refs.vbClickBtn.addEventListener("click", () => runtime.actions.clickVBuck());
  refs.inventorySort.addEventListener("change", (event) => runtime.actions.updateInventorySort(event.target.value));
  refs.inventoryDirectionBtn.addEventListener("click", () => runtime.actions.toggleInventoryDirection());
  refs.inventoryPrevBtn.addEventListener("click", () => runtime.actions.changeInventoryPage(-1));
  refs.inventoryNextBtn.addEventListener("click", () => runtime.actions.changeInventoryPage(1));
  refs.inventoryJumpBtn.addEventListener("click", () => {
    runtime.actions.setInventoryPage(Math.floor(toFiniteNumber(refs.inventoryJumpInput.value, 1)));
  });
  refs.inventoryJumpInput.addEventListener("keydown", (event) => {
    if (event.key === "Enter") {
      event.preventDefault();
      runtime.actions.setInventoryPage(Math.floor(toFiniteNumber(refs.inventoryJumpInput.value, 1)));
    }
  });
  refs.inventorySearch.addEventListener("input", (event) => {
    runtime.inventorySearchQuery = String(event.target.value ?? "").trim();
    runtime.actions.setInventoryPage(1);
  });
  refs.inventoryMultiToggle.addEventListener("change", (event) => {
    runtime.actions.setInventoryMultiSelectEnabled(event.target.checked);
  });
  refs.inventorySelectAllPageBtn.addEventListener("click", () => {
    runtime.actions.selectInventoryPage(runtime.lastVisibleInventoryUids);
  });
  refs.inventoryClearSelectionBtn.addEventListener("click", () => {
    runtime.actions.clearInventorySelection();
  });
  refs.inventoryBulkBelowBtn.addEventListener("click", () => {
    runtime.actions.requestBulkSellBelow(toFiniteNumber(refs.inventoryBulkThreshold.value, 0));
  });
  refs.inventoryBulkRarity.addEventListener("change", () => {
    updateBulkRarityButtonLabel();
  });
  refs.inventoryBulkRarityBtn.addEventListener("click", () => {
    runtime.actions.requestBulkSellRarity(refs.inventoryBulkRarity.value);
  });

  refs.casinoConvertSelectedBtn.addEventListener("click", () => runtime.actions.convertSelectedInventoryToChips());
  for (const button of refs.casinoGameTabs) {
    button.addEventListener("click", () => {
      setCasinoGameTab(button.dataset.casinoTab);
    });
  }
  refs.casinoCoinflipHeadsBtn.addEventListener("click", () => {
    runtime.coinflipChoice = "heads";
  });
  refs.casinoCoinflipTailsBtn.addEventListener("click", () => {
    runtime.coinflipChoice = "tails";
  });
  refs.casinoCoinflipPlayBtn.addEventListener("click", () => {
    const bet = Math.floor(toFiniteNumber(refs.casinoCoinflipBet.value, 0));
    runtime.actions.playCoinflip(bet, runtime.coinflipChoice);
  });
  refs.casinoSlotsMaxBtn.addEventListener("click", () => {
    refs.casinoSlotsBet.value = refs.casinoSlotsMaxBtn.dataset.maxBet ?? "1";
  });
  refs.casinoSlotsSpinBtn.addEventListener("click", () => {
    const bet = Math.floor(toFiniteNumber(refs.casinoSlotsBet.value, 0));
    runtime.actions.playSlotsSpin(bet);
  });
  refs.casinoSlotsAutoBtn.addEventListener("click", () => {
    const bet = Math.floor(toFiniteNumber(refs.casinoSlotsBet.value, 0));
    runtime.actions.toggleSlotsAutoSpin(bet);
  });
  refs.casinoSlotsStopBtn.addEventListener("click", () => {
    runtime.actions.stopSlotsAutoSpin();
  });
  refs.casinoSlotsTableToggle.addEventListener("click", () => {
    runtime.slotsTableExpanded = !runtime.slotsTableExpanded;
  });
  refs.casinoJackpotEnterBtn.addEventListener("click", () => {
    const entry = Math.floor(toFiniteNumber(refs.casinoJackpotEntry.value, 0));
    runtime.actions.jackpotEnter(entry);
  });
  refs.casinoJackpotStartBtn.addEventListener("click", () => {
    runtime.actions.jackpotStartRound();
  });
  refs.casinoJackpotPlayAgainBtn.addEventListener("click", () => {
    runtime.actions.jackpotReset();
  });
  for (const button of refs.chipPackButtons) {
    button.addEventListener("click", () => runtime.actions.buyChipPack(button.dataset.pack));
  }

  refs.prestigeBtn.addEventListener("click", () => runtime.actions.prestige());

  refs.settingSound.addEventListener("change", (event) => runtime.actions.updateSetting("sound", event.target.checked));
  refs.settingSoundVolume?.addEventListener("input", (event) => {
    runtime.actions.updateSetting("soundVolume", toFiniteNumber(event.target.value, 0.6));
  });
  refs.settingsTestSoundBtn?.addEventListener("click", () => {
    runtime.actions.testSound();
  });
  refs.settingAnimations.addEventListener("change", (event) => runtime.actions.updateSetting("animations", event.target.checked));
  refs.settingReduceMotion?.addEventListener("change", (event) => runtime.actions.updateSetting("reduceMotion", event.target.checked));
  refs.settingCasinoSafety.addEventListener("change", (event) => runtime.actions.updateSetting("casinoSafety", event.target.checked));
  refs.settingAutoOpenEnabled.addEventListener("change", (event) => runtime.actions.updateSetting("autoOpenEnabled", event.target.checked));
  refs.settingAutoOpenChestId?.addEventListener("change", (event) => runtime.actions.updateSetting("autoOpenChestId", event.target.value));
  refs.settingAutoOpenInterval?.addEventListener("input", (event) => {
    runtime.actions.updateSetting("autoOpenIntervalMs", Math.floor(toFiniteNumber(event.target.value, 1200)));
  });
  refs.settingsAutoOpenToggleBtn?.addEventListener("click", () => {
    runtime.actions.toggleAutoOpen();
  });
  refs.settingAutoSellEnabled.addEventListener("change", (event) => runtime.actions.updateSetting("autoSellEnabled", event.target.checked));
  refs.settingAutoSellThreshold.addEventListener("input", (event) => {
    runtime.actions.updateSetting("autoSellThreshold", toFiniteNumber(event.target.value, 0));
  });
  refs.settingsAutoSellApplyBtn?.addEventListener("click", () => {
    runtime.actions.applyAutoSellNow();
  });
  refs.settingShowEconomyDebug.addEventListener("change", (event) => {
    runtime.actions.updateSetting("showEconomyDebug", event.target.checked);
  });
  refs.settingShowDeveloperQA?.addEventListener("change", (event) => {
    runtime.actions.updateSetting("showDeveloperQA", event.target.checked);
  });
  refs.settingsImportBtn.addEventListener("click", () => openImportSaveModal());
  refs.settingsExportBtn.addEventListener("click", () => runtime.actions.exportSave());
  refs.settingsCopyBtn?.addEventListener("click", () => runtime.actions.copySaveToClipboard());
  refs.settingsPasteBtn?.addEventListener("click", async () => {
    try {
      const text = await runtime.actions.readClipboardText();
      openImportSaveModal(text);
    } catch (error) {
      pushToast(error.message ?? "Clipboard read failed.", "warning");
    }
  });
  refs.settingsRestoreBackupBtn?.addEventListener("click", () => runtime.actions.restoreBackup());
  refs.settingsResetBtn.addEventListener("click", () => runtime.actions.requestResetSaveConfirmation());
  refs.settingsQaGiveVbBtn?.addEventListener("click", () => runtime.actions.qaGiveMillionVB?.());
  refs.settingsQaGiveChipsBtn?.addEventListener("click", () => runtime.actions.qaGiveMillionChips?.());
  refs.settingsQaGiveChestsBtn?.addEventListener("click", () => runtime.actions.qaGiveTenEachChest?.());
  refs.settingsQaOpen50StandardBtn?.addEventListener("click", () => runtime.actions.qaOpen50StandardChestsQuickly?.());
  refs.settingsQaSimOfflineBtn?.addEventListener("click", () => runtime.actions.qaSimulate8hOffline?.());

  refs.shopDiscountToggle.addEventListener("click", () => {
    runtime.discountDetailsExpanded = !runtime.discountDetailsExpanded;
    refs.shopDiscountDetails.classList.toggle("hidden", !runtime.discountDetailsExpanded);
    refs.shopDiscountToggle.textContent = runtime.discountDetailsExpanded
      ? "Hide Discount Math"
      : "Discount Math Details";
  });

  refs.revealAddBtn?.addEventListener("click", () => {
    if (!runtime.activeReveal?.uid) {
      closeChestOverlay();
      return;
    }
    runtime.actions.keepRevealedItem(runtime.activeReveal.uid);
    closeChestOverlay();
  });

  refs.revealSellBtn?.addEventListener("click", () => {
    if (!runtime.activeReveal?.uid) {
      closeChestOverlay();
      return;
    }
    runtime.actions.sellRevealedItem(runtime.activeReveal.uid);
    closeChestOverlay();
  });

  refs.revealConvertBtn?.addEventListener("click", () => {
    if (!runtime.activeReveal?.uid) {
      closeChestOverlay();
      return;
    }
    runtime.actions.convertRevealedItem(runtime.activeReveal.uid);
    closeChestOverlay();
  });

  refs.revealOpenAgainBtn?.addEventListener("click", () => {
    const chestId = runtime.activeReveal?.chestId;
    closeChestOverlay();
    if (chestId) {
      runtime.actions.openOwnedChest(chestId);
    }
  });

  refs.chestOverlay?.addEventListener("click", (event) => {
    if (event.target === refs.chestOverlay && refs.chestRevealStage && !refs.chestRevealStage.classList.contains("hidden")) {
      closeChestOverlay();
    }
  });

  refs.modalBackdrop.addEventListener("click", (event) => {
    if (event.target === refs.modalBackdrop) {
      closeModal();
    }
  });
  refs.modalCancelBtn.addEventListener("click", () => closeModal());
  refs.modalInput.addEventListener("input", () => {
    updateModalConfirmState();
  });
  refs.modalCheckbox?.addEventListener("change", () => {
    updateModalConfirmState();
  });
  refs.modalConfirmBtn.addEventListener("click", () => {
    if (!runtime.modalConfig || typeof runtime.modalConfig.onConfirm !== "function") {
      closeModal();
      return;
    }

    updateModalConfirmState();
    if (refs.modalConfirmBtn.disabled) {
      return;
    }

    try {
      const input = refs.modalInput.value.trim();
      runtime.modalConfig.onConfirm(input, { checkboxChecked: Boolean(refs.modalCheckbox?.checked) });
      closeModal();
    } catch (error) {
      setModalError(error.message ?? "Action failed.");
    }
  });
  document.addEventListener("keydown", handleModalKeydown);
}

function subscribeToEvents() {
  subscribe("notify", (payload) => {
    if (!payload?.message) {
      return;
    }
    pushToast(payload.message, payload.type ?? "info");
  });

  subscribe("earn:click", (payload) => {
    const amount = Math.max(0, safeNumber(payload?.amount, 0));
    const animationsEnabled = payload?.animationsEnabled !== false;
    spawnEarnClickFeedback(amount, animationsEnabled);
  });

  subscribe("casino:result", (payload) => {
    if (payload?.text) {
      runtime.lastCasinoResult = payload.text;
    }
  });

  subscribe("casino:coinflip", (payload) => {
    if (!payload) {
      return;
    }
    runtime.lastCasinoResult = payload.win
      ? `Coinflip Win (+${formatNumber(payload.net)} chips)`
      : `Coinflip Lose (${formatNumber(payload.net)} chips)`;

    refs.casinoCoin.classList.remove("flipping");
    void refs.casinoCoin.offsetWidth;
    if (payload.animationsEnabled) {
      refs.casinoCoin.classList.add("flipping");
    }
  });

  subscribe("casino:slots", (payload) => {
    if (!payload) {
      return;
    }
    runtime.lastCasinoResult = payload.payout > 0
      ? `Slots ${payload.symbolName} (+${formatNumber(payload.net)} chips)`
      : `Slots No Match (${formatNumber(payload.net)} chips)`;
    animateSlotsReels(payload);
  });

  subscribe("casino:jackpot", (payload) => {
    if (!payload) {
      return;
    }
    runtime.lastCasinoResult = payload.won
      ? `Jackpot Win (+${formatNumber(payload.net)} chips)`
      : `Jackpot Lose (${formatNumber(payload.net)} chips)`;

    if (runtime.jackpotSpinTimer) {
      clearTimeout(runtime.jackpotSpinTimer);
      runtime.jackpotSpinTimer = null;
    }

    const participants = Array.isArray(payload.participants) ? payload.participants : [];
    renderJackpotWheelSegments(participants, "", payload.animationsEnabled);

    const finish = () => {
      renderJackpotWheelSegments(participants, payload.winnerId ?? "", false);
    };

    if (payload.animationsEnabled) {
      runtime.jackpotSpinTimer = setTimeout(finish, 1500);
    } else {
      finish();
    }
  });

  subscribe("inventory:bulk", (payload) => {
    if (!payload || typeof payload !== "object") {
      return;
    }

    const modeLabel = payload.mode === "rarity"
      ? `rarity ${toRarityTitle(payload.value)}`
      : `below ${formatNumber(payload.value)} VB`;
    runtime.lastInventoryBulkSummary = `Last bulk sell: ${formatNumber(payload.count)} item(s) ${modeLabel} for +${formatNumber(payload.totalGainVB)} VB`;
  });

  subscribe("modal:confirm", (payload) => {
    openModal({
      mode: payload?.mode ?? "confirm",
      title: payload.title ?? "Confirm",
      message: payload.message ?? "",
      confirmLabel: payload.confirmLabel ?? "Confirm",
      cancelLabel: payload.cancelLabel ?? "Cancel",
      onConfirm: (inputText, meta) => payload.onConfirm?.(inputText, meta),
      defaultValue: payload?.defaultValue ?? "",
      inputPlaceholder: payload?.inputPlaceholder ?? "",
      checkbox: payload?.checkbox,
      validateInput: payload?.validateInput
    });
  });

  subscribe("modal:message", (payload) => {
    openModal({
      mode: "confirm",
      title: payload?.title ?? "Notice",
      message: payload?.message ?? "",
      confirmLabel: payload?.confirmLabel ?? "Close",
      hideCancel: true,
      onConfirm: () => {}
    });
  });

  subscribe("chest:opening", (payload) => {
    if (!payload?.chestId) {
      return;
    }

    runtime.openingChests.add(payload.chestId);
    showOpeningOverlay(payload);
  });

  subscribe("chest:reveal", (payload) => {
    if (!payload?.chestId) {
      return;
    }

    runtime.openingChests.delete(payload.chestId);
    showRevealOverlay(payload);
  });
}

export function initUI(actions) {
  runtime.actions = actions;
  runtime.inventorySearchQuery = "";
  runtime.lastInventoryBulkSummary = "No bulk action yet.";
  runtime.lastVisibleInventoryUids = [];
  runtime.upgradesActiveCategory = UPGRADE_CATEGORY_META[0]?.id ?? "money_per_click";
  runtime.casinoActiveGame = "coinflip";
  runtime.coinflipChoice = "heads";
  runtime.slotsTableExpanded = false;
  runtime.slotFinalReels = ["no_match", "no_match", "no_match"];
  runtime.lastRenderedState = null;
  cacheRefs();
  buildShopTab();
  buildUpgradeCards();
  buildAchievementCards();
  updateBulkRarityButtonLabel();
  renderSlotsTable();
  setCasinoGameTab(runtime.casinoActiveGame);
  bindEvents();
  subscribeToEvents();
}

export function renderStartStatus(status) {
  refs.saveStatusFound.textContent = status.hasValidSave ? "Yes" : "No";
  refs.saveStatusVersion.textContent = status.hasValidSave ? String(status.version) : "-";
  refs.saveStatusLastSaved.textContent = status.hasValidSave ? formatHumanDate(status.lastSavedAt) : "-";
  refs.saveStatusLastSeen.textContent = status.hasValidSave ? formatHumanDate(status.lastSeenAt) : "-";
  refs.saveStatusMessage.textContent = status.error || (status.hasValidSave ? "Save ready." : "No valid save found.");
}

export function setStartButtonsState(hasValidSave) {
  refs.continueBtn.disabled = !hasValidSave;
  refs.exportSaveBtn.disabled = !hasValidSave;
  refs.resetSaveBtn.disabled = !hasValidSave;
}

export function setOfflinePanel(offer) {
  const amount = toFiniteNumber(offer?.amount, 0);
  if (amount <= 0.0001) {
    refs.offlinePanel.classList.add("hidden");
    return;
  }

  refs.offlinePanelText.textContent = `Welcome back! You earned +${formatNumber(amount)} VB while offline.`;
  refs.offlinePanel.classList.remove("hidden");
}

export function showStartScreen() {
  refs.startScreen.classList.remove("hidden");
  refs.gameScreen.classList.add("hidden");
}

export function showGameScreen() {
  refs.startScreen.classList.add("hidden");
  refs.gameScreen.classList.remove("hidden");
}

export function openTab(tabId) {
  setTab(tabId);
}

export function render(state, context = {}) {
  runtime.lastRenderedState = state;
  document.body.classList.toggle("animations-off", !state.settings.animations);

  refs.headerVb.textContent = formatNumber(state.currencies.vb);
  refs.headerChips.textContent = formatNumber(state.currencies.chips);
  refs.headerPrestige.textContent = formatNumber(state.prestige.count);

  const xp = getXpProgressFromState(state);
  refs.headerLevel.textContent = String(xp.level);
  refs.headerXpLabel.textContent = `${formatNumber(xp.currentXp)} / ${formatNumber(xp.toNext)} XP`;
  refs.headerXpFill.style.width = `${Math.round(xp.ratio * 100)}%`;
  const xpTooltip = `Upgrade XP Mult: x${formatNumber(xp.upgradeXpMult)}\nPrestige XP Mult: x${formatNumber(xp.prestigeXpMult)}\nAchievement XP Mult: x${formatNumber(xp.achievementXpMult)}\nTotal: x${formatNumber(xp.totalXpMult)}`;
  refs.headerXpFill.title = xpTooltip;
  if (refs.headerXpBar) {
    refs.headerXpBar.title = xpTooltip;
  }

  refs.earnVbTotal.textContent = formatNumber(state.currencies.vb);
  refs.earnVbPerClick.textContent = formatNumber(state.rates.vbPerClick);
  refs.earnVbPerSecond.textContent = formatNumber(state.rates.vbPerSecond);
  refs.earnNetVBPerMinute.textContent = formatNumber(safeNumber(context.netVBPerMinute, 0));
  refs.earnClicksPerMinute.textContent = formatNumber(safeNumber(context.clicksPerMinuteEstimate, 0));
  refs.earnOfflineMultiplier.textContent = `${formatNumber(safeNumber(context.offlineMultiplier, 0) * 100)}%`;

  const offlineCapSeconds = Math.max(0, Math.floor(safeNumber(context.offlineCapSeconds, 28800)));
  refs.earnOfflineCap.textContent = `${formatNumber(offlineCapSeconds / 3600)}h`;

  const debug = context.debug ?? {};
  refs.debugPanel.classList.toggle("hidden", !state.settings.showEconomyDebug);
  refs.debugLastSeen.textContent = formatHumanDate(debug.lastSeenAt ?? state.meta.lastSeenAt);
  refs.debugLastTick.textContent = formatHumanDate(debug.lastTickAt ?? state.meta.lastTickAt);
  refs.debugPendingOfflineVB.textContent = formatNumber(debug.pendingOfflineVB ?? state.meta.pendingOfflineVB);
  refs.debugOfflineSecondsPreview.textContent = formatNumber(debug.offlineSecondsPreview ?? 0);

  const invariantViolations = Array.isArray(debug.invariantViolations) ? debug.invariantViolations : [];
  refs.debugInvariantsStatus.textContent = invariantViolations.length === 0 ? "OK" : invariantViolations.join("; ");

  renderShopTab(state);
  renderInventory(state);
  renderCasino(state);
  renderUpgradesTab(state);
  renderAchievementsTab(state);

  for (const button of refs.chipPackButtons) {
    const pack = CHIP_PACKS.find((entry) => entry.id === button.dataset.pack);
    if (!pack) {
      continue;
    }

    button.textContent = `${pack.name} (${formatNumber(pack.vbCost)} VB => ${formatNumber(pack.chips)} Chips)`;
    button.disabled = state.currencies.vb < pack.vbCost;
  }

  const prestigePreview = getPrestigePreview(state);
  refs.prestigeCurrentLevel.textContent = formatNumber(prestigePreview.level);
  refs.prestigeCount.textContent = formatNumber(state.prestige.count);
  refs.prestigePoints.textContent = formatNumber(state.prestige.points);
  refs.prestigePointsGain.textContent = formatNumber(prestigePreview.pointsGained);
  refs.prestigeXpMult.textContent = `x${formatNumber(prestigePreview.currentXpMultiplier)}`;
  refs.prestigeNextXpMult.textContent = `x${formatNumber(prestigePreview.nextXpMultiplier)}`;
  refs.prestigeStatusLine.textContent = prestigePreview.unlocked
    ? "Prestige is available. Confirm to reset progression and gain permanent XP multiplier."
    : `Reach level ${formatNumber(prestigePreview.unlockLevel)} to unlock prestige.`;
  refs.prestigeBtn.disabled = !prestigePreview.unlocked;
  refs.prestigeBtn.textContent = prestigePreview.unlocked
    ? `Prestige (+${formatNumber(prestigePreview.pointsGained)} Point${prestigePreview.pointsGained === 1 ? "" : "s"})`
    : `Need Level ${formatNumber(prestigePreview.unlockLevel)}`;

  refs.settingSound.checked = state.settings.sound;
  if (refs.settingSoundVolume && document.activeElement !== refs.settingSoundVolume) {
    refs.settingSoundVolume.value = String(state.settings.soundVolume);
    refs.settingSoundVolume.title = `${Math.round(state.settings.soundVolume * 100)}%`;
  }
  if (refs.settingSoundVolumeLabel) {
    refs.settingSoundVolumeLabel.textContent = `${Math.round(state.settings.soundVolume * 100)}%`;
  }
  refs.settingAnimations.checked = state.settings.animations;
  if (refs.settingReduceMotion) {
    refs.settingReduceMotion.checked = state.settings.reduceMotion;
  }
  refs.settingCasinoSafety.checked = state.settings.casinoSafety;
  refs.settingAutoOpenEnabled.checked = state.settings.autoOpenEnabled;
  if (refs.settingAutoOpenChestId && document.activeElement !== refs.settingAutoOpenChestId) {
    refs.settingAutoOpenChestId.value = state.settings.autoOpenChestId;
  }
  if (refs.settingAutoOpenInterval && document.activeElement !== refs.settingAutoOpenInterval) {
    refs.settingAutoOpenInterval.value = String(state.settings.autoOpenIntervalMs);
  }
  if (refs.settingAutoOpenIntervalLabel) {
    refs.settingAutoOpenIntervalLabel.textContent = `${formatNumber(state.settings.autoOpenIntervalMs / 1000)}s`;
  }
  refs.settingAutoSellEnabled.checked = state.settings.autoSellEnabled;
  refs.settingShowEconomyDebug.checked = state.settings.showEconomyDebug;
  if (refs.settingShowDeveloperQA) {
    refs.settingShowDeveloperQA.checked = Boolean(state.settings.showDeveloperQA);
  }
  if (refs.settingsDeveloperQAPanel) {
    refs.settingsDeveloperQAPanel.classList.toggle("hidden", !Boolean(state.settings.showDeveloperQA));
  }

  if (document.activeElement !== refs.settingAutoSellThreshold) {
    refs.settingAutoSellThreshold.value = String(state.settings.autoSellThreshold);
  }

  const autoSellPreview = context.autoSellPreview ?? { count: 0, totalGainVB: 0 };
  if (refs.settingsAutoSellPreview) {
    refs.settingsAutoSellPreview.textContent = `Would sell: ${formatNumber(autoSellPreview.count)} item(s) for ~${formatNumber(autoSellPreview.totalGainVB)} VB`;
  }

  const autoOpenStatus = context.autoOpenStatus ?? {};
  if (refs.settingsAutoOpenStatus) {
    refs.settingsAutoOpenStatus.textContent = autoOpenStatus.statusText ?? "Auto open is disabled.";
  }
  if (refs.settingsAutoOpenToggleBtn) {
    refs.settingsAutoOpenToggleBtn.textContent = state.settings.autoOpenEnabled ? "Stop Auto Open" : "Start Auto Open";
  }

  if (refs.settingsDataVersion) {
    refs.settingsDataVersion.textContent = String(state.meta.version ?? "-");
  }
  if (refs.settingsDataLastSaved) {
    refs.settingsDataLastSaved.textContent = formatHumanDate(state.meta.lastSavedAt);
  }
  if (refs.settingsDataLastSeen) {
    refs.settingsDataLastSeen.textContent = formatHumanDate(state.meta.lastSeenAt);
  }
  if (refs.settingsDataPlaytime) {
    refs.settingsDataPlaytime.textContent = formatDurationHHMMSS(safeNumber(context.playtimeMs, 0));
  }
  if (refs.settingsRestoreBackupBtn) {
    refs.settingsRestoreBackupBtn.disabled = !Boolean(context.hasBackupSave);
  }
}

```

## File: $file
```js
import { CLOCK_WARNING_COOLDOWN_MS, OFFLINE_CAP_SECONDS, TAB_IDS } from "./config.js";
import {
  ACHIEVEMENT_CATALOG,
  CASINO_CONFIG,
  CHEST_IDS,
  CHIP_PACKS,
  PRESTIGE_CONFIG,
  RARITY_ORDER,
  SLOT_SYMBOLS,
  UPGRADE_CATALOG
} from "./data.js";
import {
  auditEconomyInvariant,
  autoFixEconomyInvariant,
  computeOfflineMultiplier,
  computeOfflinePreview,
  computeOfflineSeconds,
  computeOfflineVB,
  startEconomyLoop,
  startRenderLoop,
  stopLoops
} from "./economy.js";
import {
  playCasinoFlip,
  playCasinoLose,
  playCasinoWin,
  playChestWhoosh,
  playJackpotLose,
  playJackpotSpin,
  playJackpotWin,
  playRarePing,
  playUiClickBlip,
  playSlotsLose,
  playSlotsSpin,
  playSlotsWin,
  playUiTestBlip,
  resumeAudioContext
} from "./audio.js";
import { emit, subscribe } from "./events.js";
import {
  copySaveToClipboard,
  exportSave,
  hasBackupSave,
  importSave,
  inspectSave,
  loadState,
  resetSave,
  restoreBackupSave,
  saveState,
  startAutosave,
  stopAutosave
} from "./save.js";
import {
  applyPrestigeResetInState,
  adjustOwnedChestCount,
  createDefaultState,
  getState,
  setChestCooldownEnd,
  setState,
  updateState
} from "./state.js";
import {
  computeChestPriceVB,
  createChestDropResult,
  getChestById,
  getChestCooldownRemainingSeconds,
  getOwnedChestCount
} from "./shop.js";
import {
  bulkSellBelowInState,
  bulkSellRarityInState,
  convertItemInState,
  normalizeInventorySort,
  previewBulkSellBelow,
  previewBulkSellRarity,
  sellItemInState
} from "./inventory.js";
import {
  buildCoinflipOutcomeSummary,
  buildSlotsOutcomeSummary,
  coinflipPlayInState,
  convertSelectedInventoryToChipsInState,
  getAutoSpinSafetyPreview,
  getSelectedInventoryConversionPreview,
  jackpotEnterInState,
  jackpotStartRoundInState,
  shouldConfirmCasinoBet,
  slotsSpinInState,
  validateCasinoBet
} from "./casino.js";
import { purchaseUpgradeInState } from "./upgrades.js";
import { claimAchievementInState } from "./achievements.js";
import {
  formatIntegrityErrorMessage,
  runDataIntegrityValidation
} from "./integrity.js";
import {
  addXpInState,
  getPrestigePreview
} from "./xp.js";
import {
  initUI,
  openTab,
  render,
  renderStartStatus,
  setOfflinePanel,
  setStartButtonsState,
  showGameScreen,
  showStartScreen
} from "./ui.js";
import {
  clamp,
  createUid,
  formatNumber,
  readTextFromClipboard,
  safeNumber,
  toFiniteNumber,
  xpToNext
} from "./utils.js";

const runtime = {
  systemsStarted: false,
  subscriptionsBound: false,
  inGame: false,
  activeTab: "earn",
  pendingEntryTab: null,
  clickTimestamps: [],
  lastInvariantViolations: [],
  openingByChest: new Set(),
  slotsAutoSpinToken: 0,
  slotsAutoSpinRunning: false,
  qaOpenBurstRunning: false,
  autoOpenToken: 0,
  autoOpenTimerId: null,
  autoOpenNextAt: 0,
  autoSellToastBatch: null,
  autoSellToastTimerId: null,
  lastSystemAudit: null
};

function notify(message, type = "info") {
  emit("notify", { message, type });
}

function createIntegrityBlockingModal(errors) {
  const existing = document.getElementById("integrity-blocker");
  if (existing) {
    existing.remove();
  }

  const backdrop = document.createElement("div");
  backdrop.id = "integrity-blocker";
  backdrop.className = "integrity-backdrop";
  backdrop.setAttribute("role", "alertdialog");
  backdrop.setAttribute("aria-modal", "true");
  backdrop.setAttribute("aria-labelledby", "integrity-title");
  backdrop.setAttribute("aria-describedby", "integrity-description");

  const message = formatIntegrityErrorMessage(errors, 80);
  backdrop.innerHTML = `
    <section class="integrity-modal">
      <h2 id="integrity-title">Data Integrity Check Failed</h2>
      <p id="integrity-description">Fix source data inconsistencies before continuing.</p>
      <pre class="integrity-errors"></pre>
    </section>
  `;
  const pre = backdrop.querySelector(".integrity-errors");
  if (pre) {
    pre.textContent = message;
  }

  document.body.appendChild(backdrop);
}

function runBootDataIntegrityCheck() {
  const report = runDataIntegrityValidation();
  if (!report.ok) {
    console.error("FNCC integrity validator failed:", report.errors);
    createIntegrityBlockingModal(report.errors);
    return report;
  }
  return report;
}

function hasElement(id) {
  return Boolean(document.getElementById(id));
}

function runSystemAuditChecklist(source = "boot") {
  const state = getState();
  const slotExpectedRtp = SLOT_SYMBOLS.reduce((sum, symbol) => {
    const probability = safeNumber(symbol?.probability, 0);
    const payout = safeNumber(symbol?.effectivePayoutMultiplier, 0);
    return sum + (probability * payout);
  }, 0);
  const requiredTabs = ["earn", "shop", "inventory", "casino", "upgrades", "achievements", "settings"];

  const checks = [
    {
      id: "start-screen-controls",
      label: "Start screen buttons and assets",
      pass: [
        "continue-btn",
        "new-game-btn",
        "import-save-btn",
        "export-save-btn",
        "reset-save-btn",
        "start-settings-btn"
      ].every(hasElement)
        && Array.from(document.querySelectorAll("#start-screen img")).length >= 2
    },
    {
      id: "main-header",
      label: "Main HUD core counters",
      pass: ["header-vb", "header-chips", "header-level", "header-xp-fill", "header-prestige"].every(hasElement)
    },
    {
      id: "tabs",
      label: "All primary tabs mounted",
      pass: requiredTabs.every((tabId) => hasElement(`panel-${tabId}`))
    },
    {
      id: "earn-ui",
      label: "Earn controls and rates",
      pass: ["vb-click-btn", "earn-vb-per-click", "earn-vb-per-second", "earn-offline-multiplier"].every(hasElement)
    },
    {
      id: "economy-formulas",
      label: "Economy formulas/caps configured",
      pass: OFFLINE_CAP_SECONDS === 28800
        && safeNumber(state.rates.vbPerClick, -1) >= 0
        && safeNumber(state.rates.vbPerSecond, -1) >= 0
    },
    {
      id: "shop-chests",
      label: "Shop chest model coverage",
      pass: CHEST_IDS.length === 6 && CHEST_IDS.every((id) => getChestById(id))
    },
    {
      id: "drop-flow",
      label: "Chest opening and reveal UI hooks",
      pass: ["chest-open-overlay", "reveal-weapon-name", "reveal-sell-btn", "reveal-convert-btn"].every(hasElement)
    },
    {
      id: "inventory-core",
      label: "Inventory action controls",
      pass: [
        "inventory-sort",
        "inventory-search",
        "inventory-bulk-below-btn",
        "inventory-bulk-rarity-btn",
        "inventory-page-label"
      ].every(hasElement)
    },
    {
      id: "casino-config",
      label: "Casino formulas and game panes",
      pass: CASINO_CONFIG.coinflip.winChance === 0.5
        && CASINO_CONFIG.coinflip.payoutMultiplier === 1.93
        && Math.abs(slotExpectedRtp - CASINO_CONFIG.slots.rtpTarget) < 1e-6
        && ["casino-panel-coinflip", "casino-panel-slots", "casino-panel-jackpot"].every(hasElement)
    },
    {
      id: "upgrades-achievements-data",
      label: "Upgrade/Achievement catalogs loaded",
      pass: UPGRADE_CATALOG.length > 0 && ACHIEVEMENT_CATALOG.length >= 12
    },
    {
      id: "achievements-ui",
      label: "Achievements tab and claim UI",
      pass: ["panel-achievements", "achievement-items"].every(hasElement)
    },
    {
      id: "xp-prestige",
      label: "XP curve and prestige gates",
      pass: xpToNext(1) === 100
        && PRESTIGE_CONFIG.unlockLevel === 50
        && safeNumber(state.prestige.xpMultiplier, 0) >= 1
    },
    {
      id: "prestige-ui",
      label: "Prestige UI controls",
      pass: ["prestige-btn", "prestige-current-level", "prestige-points-gain"].every(hasElement)
    },
    {
      id: "settings-save-tools",
      label: "Settings and save tool controls",
      pass: [
        "setting-sound",
        "setting-soundVolume",
        "setting-animations",
        "setting-autoOpenEnabled",
        "settings-import-btn",
        "settings-export-btn",
        "settings-reset-btn"
      ].every(hasElement)
    },
    {
      id: "developer-qa-tools",
      label: "Developer QA panel controls",
      pass: [
        "settings-qa-give-vb-btn",
        "settings-qa-give-chips-btn",
        "settings-qa-give-chests-btn",
        "settings-qa-open-50-standard-btn",
        "settings-qa-sim-offline-btn"
      ].every(hasElement)
    }
  ];

  const failed = checks.filter((check) => !check.pass);
  runtime.lastSystemAudit = {
    ts: Date.now(),
    source,
    checks,
    pass: failed.length === 0
  };
  emit("system:audit", runtime.lastSystemAudit);

  if (failed.length > 0) {
    console.warn("System audit failed:", failed);
    notify(`System audit flagged ${failed.length} issue(s).`, "warning");
  } else {
    console.info("System audit passed.");
  }

  return runtime.lastSystemAudit;
}

function pruneClickHistory(nowMs = Date.now()) {
  const cutoff = nowMs - 60000;
  runtime.clickTimestamps = runtime.clickTimestamps.filter((ts) => ts >= cutoff);
}

function trackClick(nowMs = Date.now()) {
  runtime.clickTimestamps.push(nowMs);
  pruneClickHistory(nowMs);
}

function getClicksPerMinuteEstimate(nowMs = Date.now()) {
  pruneClickHistory(nowMs);
  return runtime.clickTimestamps.length;
}

function buildEconomyContext(state) {
  const nowMs = Date.now();
  const clicksPerMinuteEstimate = getClicksPerMinuteEstimate(nowMs);
  const offlineMultiplier = computeOfflineMultiplier(state);
  const netVBPerMinute = (safeNumber(state.rates.vbPerSecond, 0) * 60)
    + (safeNumber(state.rates.vbPerClick, 0) * clicksPerMinuteEstimate);
  const offlineSecondsPreview = computeOfflineSeconds(state.meta.lastSeenAt, nowMs, state.meta.lastTickAt);
  const invariants = auditEconomyInvariant(state);
  const autoSellThreshold = Math.max(0, safeNumber(state.settings.autoSellThreshold, 0));
  const autoSellPreview = autoSellThreshold > 0
    ? previewBulkSellBelow(state, autoSellThreshold + Number.EPSILON)
    : { count: 0, totalGainVB: 0 };

  let autoOpenStatusText = "Auto open is disabled.";
  if (state.settings.autoOpenEnabled) {
    const owned = getOwnedChestCount(state, state.settings.autoOpenChestId);
    if (owned <= 0) {
      autoOpenStatusText = "Waiting for chests...";
    } else {
      const countdownMs = Math.max(0, runtime.autoOpenNextAt - nowMs);
      autoOpenStatusText = `Opening ${state.settings.autoOpenChestId} in ${formatNumber(countdownMs / 1000)}s`;
    }
  }

  const playtimeMs = Math.max(
    0,
    Math.floor(safeNumber(state.meta.playtimeMs, 0))
      + Math.max(0, nowMs - Math.floor(safeNumber(state.meta.sessionStartedAt, nowMs)))
  );

  runtime.lastInvariantViolations = invariants;

  return {
    clicksPerMinuteEstimate,
    netVBPerMinute,
    offlineMultiplier,
    offlineCapSeconds: OFFLINE_CAP_SECONDS,
    autoSellPreview,
    autoOpenStatus: {
      nextAtMs: runtime.autoOpenNextAt,
      statusText: autoOpenStatusText
    },
    playtimeMs,
    hasBackupSave: hasBackupSave(),
    debug: {
      lastSeenAt: state.meta.lastSeenAt,
      lastTickAt: state.meta.lastTickAt,
      pendingOfflineVB: state.meta.pendingOfflineVB,
      offlineSecondsPreview,
      invariantViolations: invariants
    }
  };
}

function maybeWarnClockChange(nowMs = Date.now()) {
  let shouldWarn = false;
  updateState((state) => {
    const lastWarning = Math.max(0, Math.floor(safeNumber(state.meta.clockWarningShownAt, 0)));
    if (nowMs - lastWarning >= CLOCK_WARNING_COOLDOWN_MS) {
      state.meta.clockWarningShownAt = nowMs;
      shouldWarn = true;
    }
  });

  if (shouldWarn) {
    notify("Clock change detected. Earnings paused for safety.", "warning");
    saveState({ touchSaveTimestamp: false, reason: "clock-warning" });
  }
}

function enforceEconomyInvariants(source = "unknown") {
  let violations = [];
  let fixes = [];

  updateState((state) => {
    violations = auditEconomyInvariant(state);
    if (violations.length > 0) {
      fixes = autoFixEconomyInvariant(state);
    }
  });

  runtime.lastInvariantViolations = auditEconomyInvariant(getState());

  if (violations.length > 0) {
    notify("Economy invariant auto-fix applied.", "warning");
    emit("economy:invariant", { source, violations, fixes });
    saveState({ touchSaveTimestamp: false, reason: `invariant-fix:${source}` });
  }
}

function awardXp(state, baseAmount, source) {
  const result = addXpInState(state, baseAmount, source);
  if (result?.hitSafetyCap) {
    notify("XP leveling safety cap reached; XP progression clamped.", "warning");
  }
  return result;
}

function setActiveTab(tabId) {
  if (!TAB_IDS.includes(tabId)) {
    return;
  }
  runtime.activeTab = tabId;
}

function preparePendingOfflineForLauncher() {
  const state = getState();
  const pending = Math.max(0, safeNumber(state.meta.pendingOfflineVB, 0));
  if (pending > 0.0001) {
    return {
      offlineVB: pending,
      offlineSeconds: Math.max(0, safeNumber(state.meta.pendingOfflineSeconds, 0)),
      offlineMultiplier: Math.max(0, safeNumber(state.meta.pendingOfflineMultiplier, 0)),
      clockTamper: false
    };
  }

  const nowMs = Date.now();
  const preview = computeOfflinePreview(state, nowMs);
  const offlineVB = computeOfflineVB(state, nowMs);
  if (preview.clockTamper) {
    maybeWarnClockChange(nowMs);
  }

  updateState((next) => {
    next.meta.pendingOfflineVB = offlineVB;
    next.meta.pendingOfflineSeconds = preview.offlineSeconds;
    next.meta.pendingOfflineMultiplier = preview.offlineMultiplier;
  });

  if (offlineVB > 0.0001) {
    saveState({ touchSaveTimestamp: false, reason: "offline-preview" });
  }

  return {
    ...preview,
    offlineVB
  };
}

function refreshLauncherState() {
  const inspected = inspectSave();

  if (!inspected.hasValidSave) {
    setState(createDefaultState());
    renderStartStatus(inspected);
    setStartButtonsState(false);
    setOfflinePanel({ amount: 0 });
    return inspected;
  }

  const loaded = loadState();
  if (!loaded) {
    renderStartStatus({
      hasValidSave: false,
      error: "Save could not be loaded."
    });
    setStartButtonsState(false);
    setOfflinePanel({ amount: 0 });
    return { hasValidSave: false };
  }

  if (!runtime.inGame) {
    updateState((state) => {
      state.meta.sessionStartedAt = Date.now();
    });
  }

  enforceEconomyInvariants("load");
  const pendingPreview = preparePendingOfflineForLauncher();
  const after = inspectSave();
  renderStartStatus(after);
  setStartButtonsState(true);
  setOfflinePanel({ amount: pendingPreview.offlineVB });
  return after;
}

function buyChest(chestId) {
  const chest = getChestById(chestId);
  if (!chest) {
    notify("Invalid chest selection.", "error");
    return false;
  }

  const nowMs = Date.now();
  let didBuy = false;
  let paidVB = 0;
  let remainingCooldown = 0;

  updateState((state) => {
    remainingCooldown = getChestCooldownRemainingSeconds(state, chestId, nowMs);
    if (remainingCooldown > 0) {
      return;
    }

    paidVB = computeChestPriceVB(state, chestId);
    if (state.currencies.vb < paidVB) {
      return;
    }

    state.currencies.vb -= paidVB;
    state.stats.totalVBSpent += paidVB;
    adjustOwnedChestCount(state, chestId, 1);
    setChestCooldownEnd(state, chestId, nowMs + (chest.cooldownSeconds * 1000));
    didBuy = true;
  });

  if (!didBuy) {
    if (remainingCooldown > 0) {
      notify(`${chest.name} is cooling down: ${remainingCooldown}s`, "warning");
    } else {
      notify("Not enough VB", "error");
    }
    return false;
  }

  saveState({ touchSaveTimestamp: false, reason: `buy-chest:${chestId}` });
  notify(`Bought 1 ${chest.name} (-${formatNumber(paidVB)} VB)`, "success");
  return true;
}

function createInventoryItemFromDrop(drop, chestId, createdAtMs) {
  const created = Math.max(0, Math.floor(safeNumber(createdAtMs, Date.now())));
  const baseValueVB = Math.max(0, safeNumber(drop.baseValueVB, 0));
  const rarity = String(drop.rarity ?? "common").toLowerCase();

  return {
    uid: createUid("item"),
    weaponId: String(drop.weaponId ?? "unknown-weapon"),
    name: String(drop.weaponName ?? "Unknown Weapon"),
    rarity,
    rarityRank: RARITY_ORDER[rarity] ?? 1,
    baseValueVB,
    createdAtMs: created,
    sourceChestId: String(chestId),
    sold: false,
    convertedToChips: false,
    iconPath: String(drop.iconPath ?? "assets/ui/v-buck-image.png"),
    value: baseValueVB,
    icon: String(drop.iconPath ?? "assets/ui/v-buck-image.png"),
    acquiredAt: new Date(created).toISOString()
  };
}

function appendRecentDrop(state, entry) {
  if (!Array.isArray(state.inventory.recentDrops)) {
    state.inventory.recentDrops = [];
  }

  state.inventory.recentDrops.unshift(entry);
  if (state.inventory.recentDrops.length > 50) {
    state.inventory.recentDrops.length = 50;
  }
}

function finalizeChestOpen(chestId, options = {}) {
  const chest = getChestById(chestId);
  const silent = Boolean(options.silent);
  const showReveal = options.showReveal !== false;
  const fromAutoOpen = Boolean(options.autoOpen);
  const skipSave = Boolean(options.skipSave);
  const nowMs = Date.now();
  let dropResult = null;
  let usedFallback = false;
  let autoSoldGainVB = 0;
  let autoSoldItemName = "";

  try {
    dropResult = createChestDropResult(chestId);
  } catch (error) {
    console.error("Chest drop roll failed, applying fallback:", error);
    usedFallback = true;
    const fallbackChest = getChestById(chestId);
    dropResult = {
      chestId,
      rarity: fallbackChest?.rarityPool?.[0] ?? "common",
      weaponId: "assault-rifle",
      weaponName: "Assault Rifle",
      iconPath: "epic-legendary_assault-rifle.png",
      baseValueVB: 1,
      rarityRank: 1
    };
  }

  const item = createInventoryItemFromDrop(dropResult, chestId, nowMs);
  let hasMore = 0;

  updateState((state) => {
    state.inventory.items.push(item);
    state.stats.totalChestsOpened += 1;
    state.stats.totalDrops += 1;
    awardXp(state, 10, "chest");

    state.inventory.openQueue.push({
      uid: item.uid,
      chestId,
      weaponId: item.weaponId,
      rarity: item.rarity,
      openedAt: new Date(nowMs).toISOString()
    });
    if (state.inventory.openQueue.length > 200) {
      state.inventory.openQueue.splice(0, state.inventory.openQueue.length - 200);
    }

    appendRecentDrop(state, {
      uid: item.uid,
      chestId,
      chestName: chest?.name ?? chestId,
      weaponId: item.weaponId,
      weaponName: item.name,
      rarity: item.rarity,
      baseValueVB: item.baseValueVB,
      timestampMs: nowMs
    });

    const threshold = Math.max(0, safeNumber(state.settings.autoSellThreshold, 0));
    if (state.settings.autoSellEnabled && threshold > 0 && item.baseValueVB < threshold) {
      const sold = sellItemInState(state, item.uid, nowMs);
      if (sold?.ok) {
        autoSoldGainVB = sold.gainVB;
        autoSoldItemName = sold.name;
      }
    }

    hasMore = getOwnedChestCount(state, chestId);
  });

  runtime.openingByChest.delete(chestId);

  const eventPayload = {
    chestId,
    chestName: chest?.name ?? chestId,
    chestImagePath: chest?.imagePath ?? "assets/chests/standard-chest.png",
    rarity: item.rarity,
    weaponId: item.weaponId,
    weaponName: item.name,
    baseValueVB: item.baseValueVB,
    uid: item.uid,
    ts: new Date(nowMs).toISOString(),
    item,
    hasMore,
    canOpenAgain: hasMore > 0
  };

  emit("chest:opened", eventPayload);
  emit("inventory:added", { uid: item.uid });
  if (showReveal) {
    emit("chest:reveal", eventPayload);
  }

  if (!skipSave) {
    saveState({ touchSaveTimestamp: false, reason: `open-chest:${chestId}` });
  }

  if (!silent && !fromAutoOpen) {
    notify(`Opened 1 ${chest?.name ?? chestId}`, "success");
  } else if (fromAutoOpen) {
    notify(`Auto-opened ${item.name} (${formatNumber(item.baseValueVB)} VB)`, "info");
  }

  if (usedFallback) {
    notify("Chest roll recovered from an opening error.", "warning");
  }

  if (autoSoldGainVB > 0) {
    queueAutoSellToast(autoSoldGainVB);
    emit("inventory:auto-sold", {
      uid: item.uid,
      name: autoSoldItemName || item.name,
      gainVB: autoSoldGainVB,
      ts: nowMs
    });
  }

  const stateForSound = getState();
  if (stateForSound.settings.sound && ["epic", "legendary", "mythic"].includes(item.rarity)) {
    playRarePing(stateForSound.settings.soundVolume);
  }

  return true;
}

function openOwnedChest(chestId, options = {}) {
  const chest = getChestById(chestId);
  if (!chest) {
    notify("Invalid chest type.", "error");
    return false;
  }

  const silent = Boolean(options.silent);
  const showReveal = options.showReveal !== false;
  const autoOpen = Boolean(options.autoOpen);

  if (runtime.openingByChest.has(chestId)) {
    if (!silent) {
      notify(`${chest.name} is already opening.`, "warning");
    }
    return false;
  }

  let reserved = false;
  let animationMs = 150;
  updateState((state) => {
    const owned = getOwnedChestCount(state, chestId);
    if (owned <= 0) {
      return;
    }

    adjustOwnedChestCount(state, chestId, -1);
    animationMs = state.settings.animations ? 900 : 150;
    reserved = true;
  });

  if (!reserved) {
    if (!silent) {
      notify(`No ${chest.name} available to open.`, "error");
    }
    return false;
  }

  runtime.openingByChest.add(chestId);
  saveState({ touchSaveTimestamp: false, reason: `open-chest-reserve:${chestId}` });

  if (showReveal) {
    emit("chest:opening", {
      chestId,
      chestName: chest.name,
      chestImagePath: chest.imagePath,
      durationMs: animationMs,
      startedAt: new Date().toISOString()
    });
  }

  const stateForSound = getState();
  if (showReveal && stateForSound.settings.sound) {
    resumeAudioContext().catch(() => {});
    playChestWhoosh(stateForSound.settings.soundVolume);
  }

  window.setTimeout(() => {
    finalizeChestOpen(chestId, { silent, showReveal, autoOpen });
  }, animationMs);

  return true;
}

function openChest(options = {}) {
  return openOwnedChest("standard", options);
}

function openOwnedChestImmediate(chestId, options = {}) {
  const chest = getChestById(chestId);
  if (!chest) {
    return false;
  }

  let reserved = false;
  updateState((state) => {
    const owned = getOwnedChestCount(state, chestId);
    if (owned <= 0) {
      return;
    }
    adjustOwnedChestCount(state, chestId, -1);
    reserved = true;
  });

  if (!reserved) {
    return false;
  }

  return finalizeChestOpen(chestId, {
    silent: true,
    showReveal: false,
    autoOpen: false,
    skipSave: Boolean(options.skipSave)
  });
}

function applyItemDisposition(uid, mode) {
  const safeUid = String(uid ?? "");
  if (!safeUid) {
    notify("Item action could not be applied.", "error");
    return false;
  }

  const nowMs = Date.now();
  let result = null;
  updateState((state) => {
    result = mode === "sell"
      ? sellItemInState(state, safeUid, nowMs)
      : convertItemInState(state, safeUid, nowMs);
  });

  if (!result?.ok) {
    if (result?.reason === "inactive") {
      notify("This item is already inactive.", "warning");
      return false;
    }

    if (result?.reason === "not-found") {
      notify("Item not found.", "error");
      return false;
    }

    notify("Item action could not be applied.", "error");
    return false;
  }

  if (mode === "sell") {
    emit("inventory:sold", {
      uid: result.uid,
      gainVB: result.gainVB,
      ts: result.ts
    });
    notify(`Sold ${result.name} for +${formatNumber(result.gainVB)} VB`, "success");
    saveState({ touchSaveTimestamp: false, reason: "inventory-sell" });
    return true;
  }

  emit("inventory:converted", {
    uid: result.uid,
    gainChips: result.gainChips,
    ts: result.ts
  });
  notify(`Converted ${result.name} to +${formatNumber(result.gainChips)} Chips`, "success");
  saveState({ touchSaveTimestamp: false, reason: "inventory-convert" });
  return true;
}

function keepRevealedItem(uid) {
  const item = getState().inventory.items.find((entry) => entry.uid === uid);
  if (!item) {
    notify("Item not found.", "error");
    return false;
  }

  notify(`${item.name} added to inventory.`, "success");
  return true;
}

function sellRevealedItem(uid) {
  return applyItemDisposition(uid, "sell");
}

function convertRevealedItem(uid) {
  return applyItemDisposition(uid, "convert");
}

function sellInventoryItem(uid) {
  return applyItemDisposition(uid, "sell");
}

function convertInventoryItem(uid) {
  return applyItemDisposition(uid, "convert");
}

function buildBulkTopItemsLine(topItems) {
  if (!Array.isArray(topItems) || topItems.length === 0) {
    return "None";
  }

  return topItems
    .slice(0, 3)
    .map((entry) => `${entry.name} (${formatNumber(entry.baseValueVB)} VB)`)
    .join(", ");
}

function shouldConfirmBulk(preview) {
  const state = getState();
  if (!state.settings.casinoSafety) {
    return false;
  }
  return preview.count > 20 || preview.totalGainVB > 10000;
}

function applyBulkSell(mode, value) {
  const nowMs = Date.now();
  let result = null;

  updateState((state) => {
    result = mode === "below"
      ? bulkSellBelowInState(state, value, nowMs)
      : bulkSellRarityInState(state, value, nowMs);
  });

  if (!result || result.count <= 0) {
    notify("No matching active items to sell.", "warning");
    return null;
  }

  const payload = {
    mode,
    value,
    count: result.count,
    totalGainVB: result.totalGainVB,
    ts: nowMs,
    topItems: result.topItems
  };

  emit("inventory:bulk", payload);
  emit("inventory:bulk-sold", payload);

  saveState({ touchSaveTimestamp: false, reason: `inventory-bulk-${mode}` });
  notify(`Sold ${result.count} items for +${formatNumber(result.totalGainVB)} VB`, "success");
  return payload;
}

function requestBulkSellBelow(thresholdVB) {
  const threshold = Math.max(0, toFiniteNumber(thresholdVB, 0));
  const preview = previewBulkSellBelow(getState(), threshold);

  if (preview.count <= 0) {
    notify("No matching active items to sell.", "warning");
    return false;
  }

  if (shouldConfirmBulk(preview)) {
    const topItems = buildBulkTopItemsLine(preview.topItems);
    emit("modal:confirm", {
      title: "Confirm Bulk Sell",
      message: `Sell ${preview.count} items below ${formatNumber(threshold)} VB for +${formatNumber(preview.totalGainVB)} VB? Top values: ${topItems}`,
      confirmLabel: "Sell Items",
      cancelLabel: "Cancel",
      onConfirm: () => {
        applyBulkSell("below", threshold);
      }
    });
    return true;
  }

  applyBulkSell("below", threshold);
  return true;
}

function requestBulkSellRarity(rarity) {
  const rarityKey = String(rarity ?? "common").toLowerCase();
  const preview = previewBulkSellRarity(getState(), rarityKey);

  if (preview.count <= 0) {
    notify("No matching active items to sell.", "warning");
    return false;
  }

  const rarityLabel = rarityKey.charAt(0).toUpperCase() + rarityKey.slice(1);
  if (shouldConfirmBulk(preview)) {
    const topItems = buildBulkTopItemsLine(preview.topItems);
    emit("modal:confirm", {
      title: "Confirm Bulk Sell",
      message: `Sell ${preview.count} ${rarityLabel} item(s) for +${formatNumber(preview.totalGainVB)} VB? Top values: ${topItems}`,
      confirmLabel: "Sell Items",
      cancelLabel: "Cancel",
      onConfirm: () => {
        applyBulkSell("rarity", rarityKey);
      }
    });
    return true;
  }

  applyBulkSell("rarity", rarityKey);
  return true;
}

function updateInventorySort(sortKey) {
  updateState((state) => {
    state.inventory.sort = normalizeInventorySort(sortKey);
    state.inventory.page = 1;
  });
  saveState({ touchSaveTimestamp: false, reason: "inventory-sort" });
}

function toggleInventoryDirection() {
  updateState((state) => {
    state.inventory.ascending = !state.inventory.ascending;
    state.inventory.page = 1;
  });
  saveState({ touchSaveTimestamp: false, reason: "inventory-direction" });
}

function setInventoryPage(page) {
  updateState((state) => {
    state.inventory.page = Math.max(1, Math.floor(toFiniteNumber(page, 1)));
  });
  saveState({ touchSaveTimestamp: false, reason: "inventory-page" });
}

function changeInventoryPage(delta) {
  updateState((state) => {
    state.inventory.page = Math.max(1, state.inventory.page + Math.floor(toFiniteNumber(delta, 0)));
  });
  saveState({ touchSaveTimestamp: false, reason: "inventory-page" });
}

function setInventoryMultiSelectEnabled(enabled) {
  updateState((state) => {
    state.inventory.multiSelectEnabled = Boolean(enabled);
  });
  saveState({ touchSaveTimestamp: false, reason: "inventory-multi-select" });
}

function setInventoryItemSelected(uid, selected) {
  const safeUid = String(uid ?? "");
  if (!safeUid) {
    return;
  }

  updateState((state) => {
    if (!state.inventory.selected || typeof state.inventory.selected !== "object") {
      state.inventory.selected = {};
    }

    if (selected) {
      state.inventory.selected[safeUid] = true;
    } else {
      delete state.inventory.selected[safeUid];
    }
  });
  saveState({ touchSaveTimestamp: false, reason: "inventory-select" });
}

function selectInventoryPage(uids) {
  const safeUids = Array.isArray(uids)
    ? uids.map((uid) => String(uid ?? "").trim()).filter(Boolean)
    : [];

  updateState((state) => {
    if (!state.inventory.selected || typeof state.inventory.selected !== "object") {
      state.inventory.selected = {};
    }

    for (const uid of safeUids) {
      state.inventory.selected[uid] = true;
    }
  });
  saveState({ touchSaveTimestamp: false, reason: "inventory-select-page" });
}

function clearInventorySelection() {
  updateState((state) => {
    state.inventory.selected = {};
  });
  saveState({ touchSaveTimestamp: false, reason: "inventory-clear-selection" });
}

function queueAutoSellToast(gainVB) {
  if (!runtime.autoSellToastBatch) {
    runtime.autoSellToastBatch = { count: 0, totalGainVB: 0 };
  }
  runtime.autoSellToastBatch.count += 1;
  runtime.autoSellToastBatch.totalGainVB += Math.max(0, safeNumber(gainVB, 0));

  if (runtime.autoSellToastTimerId !== null) {
    return;
  }

  runtime.autoSellToastTimerId = window.setTimeout(() => {
    runtime.autoSellToastTimerId = null;
    const batch = runtime.autoSellToastBatch;
    runtime.autoSellToastBatch = null;
    if (!batch || batch.count <= 0) {
      return;
    }
    notify(`Auto-sold ${batch.count} item${batch.count === 1 ? "" : "s"} (+${formatNumber(batch.totalGainVB)} VB)`, "info");
  }, 2000);
}

function clearAutoOpenTimer() {
  if (runtime.autoOpenTimerId !== null) {
    clearTimeout(runtime.autoOpenTimerId);
    runtime.autoOpenTimerId = null;
  }
}

function stopAutoOpenController() {
  runtime.autoOpenToken += 1;
  clearAutoOpenTimer();
  runtime.autoOpenNextAt = 0;
}

function scheduleAutoOpenTick(token) {
  const state = getState();
  if (!runtime.inGame || token !== runtime.autoOpenToken || !state.settings.autoOpenEnabled) {
    runtime.autoOpenNextAt = 0;
    return;
  }

  const intervalMs = Math.max(200, Math.min(5000, Math.floor(safeNumber(state.settings.autoOpenIntervalMs, 1200))));
  runtime.autoOpenNextAt = Date.now() + intervalMs;
  runtime.autoOpenTimerId = window.setTimeout(() => {
    runtime.autoOpenTimerId = null;
    if (token !== runtime.autoOpenToken) {
      return;
    }

    const live = getState();
    if (!live.settings.autoOpenEnabled) {
      runtime.autoOpenNextAt = 0;
      return;
    }

    const selectedChestId = live.settings.autoOpenChestId;
    if (getOwnedChestCount(live, selectedChestId) > 0) {
      openOwnedChest(selectedChestId, {
        silent: true,
        showReveal: false,
        autoOpen: true
      });
    }

    scheduleAutoOpenTick(token);
  }, intervalMs);
}

function syncAutoOpenController() {
  const state = getState();
  if (!runtime.inGame || !state.settings.autoOpenEnabled) {
    stopAutoOpenController();
    return;
  }

  runtime.autoOpenToken += 1;
  clearAutoOpenTimer();
  const token = runtime.autoOpenToken;
  scheduleAutoOpenTick(token);
}

function runAutomation() {
  const state = getState();
  if (!state.settings.autoOpenEnabled) {
    runtime.autoOpenNextAt = 0;
  }
}

function buyUpgrade(upgradeId) {
  let result = null;
  const nowMs = Date.now();

  updateState((state) => {
    result = purchaseUpgradeInState(state, upgradeId, nowMs);
    if (result?.ok) {
      awardXp(state, 18, "bonus");
    }
  });

  if (!result?.ok) {
    notify(result?.reason ?? "Upgrade unavailable.", "error");
    return;
  }

  emit("upgrade:purchased", {
    upgradeId: result.upgrade.id,
    newLevel: result.newLevel,
    ts: result.ts
  });

  saveState({ touchSaveTimestamp: false, reason: `buy-upgrade:${result.upgrade.id}` });
  notify(`Purchased ${result.upgrade.name} (${result.effectText})`, "success");
}

function buyChipPack(packId) {
  const pack = CHIP_PACKS.find((entry) => entry.id === packId);
  if (!pack) {
    return;
  }

  let success = false;
  updateState((state) => {
    if (state.currencies.vb < pack.vbCost) {
      return;
    }

    state.currencies.vb -= pack.vbCost;
    state.stats.totalVBSpent += pack.vbCost;
    state.currencies.chips += pack.chips;
    success = true;
  });

  if (!success) {
    notify("Not enough V-Bucks for that chip pack.", "error");
    return;
  }

  saveState({ touchSaveTimestamp: false, reason: "buy-chip-pack" });
  notify(`Purchased ${pack.name}.`, "success");
}

function requestCasinoBetConfirmation(gameName, bet, summary, onConfirm) {
  const state = getState();
  const chips = Math.max(0, safeNumber(state.currencies.chips, 0));
  if (!shouldConfirmCasinoBet(state, bet)) {
    onConfirm();
    return;
  }

  emit("modal:confirm", {
    title: `${gameName} Safety Check`,
    message: `${gameName}\nBet: ${formatNumber(bet)} chips\nCurrent chips: ${formatNumber(chips)}\n${summary}`,
    confirmLabel: "Place Bet",
    cancelLabel: "Cancel",
    onConfirm
  });
}

function getSlotsSafetySummary(bet) {
  let bestMultiplier = 0;
  for (const symbol of SLOT_SYMBOLS) {
    const multiplier = safeNumber(symbol.effectivePayoutMultiplier, 0);
    if (multiplier > bestMultiplier) {
      bestMultiplier = multiplier;
    }
  }

  const bestPayout = Math.max(0, bestMultiplier * safeNumber(bet, 0));
  return buildSlotsOutcomeSummary(bet, "Best-case", bestPayout);
}

function stopSlotsAutoSpin() {
  runtime.slotsAutoSpinToken += 1;
  runtime.slotsAutoSpinRunning = false;

  updateState((state) => {
    state.casino.slots.autoSpinOn = false;
    state.casino.slots.autoSpinUntilStop = false;
    state.casino.slots.spinsRemaining = 0;
  });
  saveState({ touchSaveTimestamp: false, reason: "casino-slots-stop-auto" });
}

function performSlotsSpin(betAmount, options = {}) {
  const bet = Math.floor(toFiniteNumber(betAmount, 0));
  const validation = validateCasinoBet(getState(), bet, { minBet: 1 });
  if (!validation.ok) {
    if (!options.silent) {
      notify(validation.reason, "error");
    }
    return null;
  }

  let spinResult = null;
  updateState((state) => {
    spinResult = slotsSpinInState(state, validation.bet, Date.now());
    if (spinResult?.ok) {
      awardXp(state, spinResult.bet, "casino");
      state.casino.slots.autoSpinOn = Boolean(options.fromAuto && runtime.slotsAutoSpinRunning);
      state.casino.slots.autoSpinUntilStop = Boolean(options.fromAuto && runtime.slotsAutoSpinRunning);
      if (state.casino.slots.spinsRemaining > 0) {
        state.casino.slots.spinsRemaining -= 1;
      }
    }
  });

  if (!spinResult?.ok) {
    if (!options.silent) {
      notify(spinResult?.reason ?? "Unable to spin slots.", "error");
    }
    return null;
  }

  const stateAfter = getState();
  if (stateAfter.settings.sound) {
    resumeAudioContext().catch(() => {});
    playSlotsSpin(stateAfter.settings.soundVolume);
    if (spinResult.payout > 0) {
      playSlotsWin(stateAfter.settings.soundVolume);
    } else {
      playSlotsLose(stateAfter.settings.soundVolume);
    }
  }

  emit("casino:slots", {
    bet: spinResult.bet,
    symbolId: spinResult.symbolId,
    symbolName: spinResult.symbolName,
    reels: spinResult.reels,
    payout: spinResult.payout,
    net: spinResult.net,
    ts: spinResult.ts,
    animationsEnabled: Boolean(stateAfter.settings.animations)
  });
  emit("casino:result", {
    text: spinResult.payout > 0
      ? `Slots ${spinResult.symbolName}: +${formatNumber(spinResult.net)} chips`
      : `Slots no match: ${formatNumber(spinResult.net)} chips`
  });
  saveState({ touchSaveTimestamp: false, reason: "casino-slots-spin" });

  if (!options.silent) {
    notify(
      spinResult.payout > 0
        ? `Slots hit ${spinResult.symbolName} (+${formatNumber(spinResult.net)} chips)`
        : `Slots miss (${formatNumber(spinResult.net)} chips)`,
      spinResult.payout > 0 ? "success" : "warning"
    );
  }

  return spinResult;
}

function playSlotsSpinWithSafety(betAmount) {
  const bet = Math.floor(toFiniteNumber(betAmount, 0));
  const validation = validateCasinoBet(getState(), bet, { minBet: 1 });
  if (!validation.ok) {
    notify(validation.reason, "error");
    return;
  }

  requestCasinoBetConfirmation(
    "Slots",
    validation.bet,
    getSlotsSafetySummary(validation.bet),
    () => {
      performSlotsSpin(validation.bet);
    }
  );
}

async function runSlotsAutoSpinLoop(token, bet) {
  while (runtime.slotsAutoSpinRunning && token === runtime.slotsAutoSpinToken) {
    const result = performSlotsSpin(bet, { fromAuto: true, silent: true });
    if (!result) {
      stopSlotsAutoSpin();
      notify("Auto-spin stopped: insufficient chips or invalid bet.", "warning");
      break;
    }

    const state = getState();
    const delay = state.settings.animations ? 900 : 250;
    await new Promise((resolve) => setTimeout(resolve, delay));
  }
}

function toggleSlotsAutoSpin(betAmount) {
  const bet = Math.floor(toFiniteNumber(betAmount, 0));
  if (runtime.slotsAutoSpinRunning) {
    stopSlotsAutoSpin();
    notify("Auto-spin stopped.", "info");
    return;
  }

  const validation = validateCasinoBet(getState(), bet, { minBet: 1 });
  if (!validation.ok) {
    notify(validation.reason, "error");
    return;
  }

  const start = () => {
    runtime.slotsAutoSpinToken += 1;
    const token = runtime.slotsAutoSpinToken;
    runtime.slotsAutoSpinRunning = true;
    updateState((state) => {
      state.casino.slots.autoSpinOn = true;
      state.casino.slots.autoSpinUntilStop = true;
      state.casino.slots.spinsRemaining = CASINO_CONFIG.safety.autoSpinPreviewSpins;
      state.casino.slots.lastSpin = state.casino.slots.lastSpin ?? null;
    });
    saveState({ touchSaveTimestamp: false, reason: "casino-slots-auto-start" });
    runSlotsAutoSpinLoop(token, validation.bet);
  };

  const state = getState();
  const previewSpend = getAutoSpinSafetyPreview(state, validation.bet);
  if (state.settings.casinoSafety) {
    emit("modal:confirm", {
      title: "Auto-spin Safety Check",
      message: `Bet: ${formatNumber(validation.bet)} chips\nThis may spend up to ${formatNumber(previewSpend)} chips before you stop.`,
      confirmLabel: "Start Auto-spin",
      cancelLabel: "Cancel",
      onConfirm: start
    });
    return;
  }

  start();
}

function playCoinflip(betAmount, choice) {
  const bet = Math.floor(toFiniteNumber(betAmount, 0));
  const validation = validateCasinoBet(getState(), bet, { minBet: 1 });
  if (!validation.ok) {
    notify(validation.reason, "error");
    return;
  }

  const safeChoice = choice === "tails" ? "tails" : "heads";
  requestCasinoBetConfirmation(
    "Coinflip",
    validation.bet,
    buildCoinflipOutcomeSummary(validation.bet),
    () => {
      let result = null;
      updateState((state) => {
        result = coinflipPlayInState(state, validation.bet, safeChoice, Date.now());
        if (result?.ok) {
          awardXp(state, result.bet, "casino");
        }
      });

      if (!result?.ok) {
        notify(result?.reason ?? "Coinflip failed.", "error");
        return;
      }

      const stateAfter = getState();
      if (stateAfter.settings.sound) {
        resumeAudioContext().catch(() => {});
        playCasinoFlip(stateAfter.settings.soundVolume);
        if (result.win) {
          playCasinoWin(stateAfter.settings.soundVolume);
        } else {
          playCasinoLose(stateAfter.settings.soundVolume);
        }
      }

      emit("casino:coinflip", {
        bet: result.bet,
        choice: result.choice,
        win: result.win,
        payout: result.payout,
        net: result.net,
        ts: result.ts,
        animationsEnabled: Boolean(stateAfter.settings.animations)
      });
      emit("casino:result", {
        text: result.win
          ? `Coinflip win: +${formatNumber(result.net)} chips`
          : `Coinflip lose: ${formatNumber(result.net)} chips`
      });
      saveState({ touchSaveTimestamp: false, reason: "casino-coinflip" });
      notify(
        result.win
          ? `Coinflip win (+${formatNumber(result.net)} chips)`
          : `Coinflip lose (${formatNumber(result.net)} chips)`,
        result.win ? "success" : "warning"
      );
    }
  );
}

function jackpotEnter(entryAmount) {
  const entry = Math.floor(toFiniteNumber(entryAmount, 0));
  const validation = validateCasinoBet(getState(), entry, {
    minBet: CASINO_CONFIG.jackpot.minEntryChips
  });
  if (!validation.ok) {
    notify(validation.reason, "error");
    return;
  }

  requestCasinoBetConfirmation(
    "Jackpot Entry",
    validation.bet,
    `Entry will lock ${formatNumber(validation.bet)} chips until round resolve.`,
    () => {
      let result = null;
      updateState((state) => {
        result = jackpotEnterInState(state, validation.bet, Date.now());
        if (result?.ok) {
          awardXp(state, result.entry, "casino");
        }
      });
      if (!result?.ok) {
        notify(result?.reason ?? "Could not enter jackpot.", "error");
        return;
      }
      saveState({ touchSaveTimestamp: false, reason: "casino-jackpot-enter" });
      notify(`Entered jackpot with ${formatNumber(validation.bet)} chips.`, "success");
      emit("casino:result", { text: `Jackpot entry: ${formatNumber(validation.bet)} chips` });
    }
  );
}

function jackpotStartRound() {
  let result = null;
  updateState((state) => {
    result = jackpotStartRoundInState(state, Date.now());
  });

  if (!result?.ok) {
    notify(result?.reason ?? "Could not start jackpot round.", "error");
    return;
  }

  const stateAfter = getState();
  if (stateAfter.settings.sound) {
    resumeAudioContext().catch(() => {});
    playJackpotSpin(stateAfter.settings.soundVolume);
    if (result.won) {
      playJackpotWin(stateAfter.settings.soundVolume);
    } else {
      playJackpotLose(stateAfter.settings.soundVolume);
    }
  }

  emit("casino:jackpot", {
    entry: result.entry,
    totalPot: result.totalPot,
    won: result.won,
    net: result.net,
    ts: result.ts,
    winnerId: result.winnerId,
    winnerName: result.winnerName,
    participants: result.participants,
    wheel: result.wheel,
    winnerSlot: result.winnerSlot,
    animationsEnabled: Boolean(stateAfter.settings.animations)
  });
  emit("casino:result", {
    text: result.won
      ? `Jackpot win: +${formatNumber(result.net)} chips`
      : `Jackpot lose: ${formatNumber(result.net)} chips`
  });
  saveState({ touchSaveTimestamp: false, reason: "casino-jackpot-round" });
  notify(
    result.won
      ? `Jackpot won (+${formatNumber(result.net)} chips)`
      : `Jackpot lost (${formatNumber(result.net)} chips)`,
    result.won ? "success" : "warning"
  );
}

function jackpotReset() {
  updateState((state) => {
    state.casino.jackpot.currentLobby = null;
  });
  saveState({ touchSaveTimestamp: false, reason: "casino-jackpot-reset" });
  notify("Jackpot lobby reset.", "info");
}

function convertSelectedInventoryToChips() {
  const state = getState();
  const preview = getSelectedInventoryConversionPreview(state);
  if (preview.count <= 0) {
    notify("No selected active inventory items to convert.", "warning");
    return;
  }

  const applyConversion = () => {
    let result = null;
    updateState((next) => {
      result = convertSelectedInventoryToChipsInState(next, Date.now());
    });

    if (!result?.ok) {
      notify(result?.reason ?? "Conversion failed.", "error");
      return;
    }

    emit("inventory:converted-bulk", {
      count: result.convertedCount,
      gainChips: result.gainChips,
      ts: result.ts
    });
    emit("casino:result", {
      text: `Converted ${formatNumber(result.convertedCount)} item(s) to +${formatNumber(result.gainChips)} chips`
    });
    saveState({ touchSaveTimestamp: false, reason: "inventory-convert-selected-casino" });
    notify(`Converted ${result.convertedCount} items to +${formatNumber(result.gainChips)} chips`, "success");
  };

  if (state.settings.casinoSafety && (preview.count > 20 || preview.gainChips > 50000)) {
    emit("modal:confirm", {
      title: "Confirm Bulk Conversion",
      message: `Convert ${formatNumber(preview.count)} selected items to ${formatNumber(preview.gainChips)} chips?`,
      confirmLabel: "Convert",
      cancelLabel: "Cancel",
      onConfirm: applyConversion
    });
    return;
  }

  applyConversion();
}

function claimAchievement(achievementId) {
  let result = null;
  updateState((state) => {
    result = claimAchievementInState(state, achievementId, Date.now());
  });

  if (!result?.ok) {
    if (result?.reason === "Already claimed.") {
      notify("Achievement already claimed.", "warning");
      return;
    }
    if (result?.reason === "Achievement not complete.") {
      notify("Achievement is still in progress.", "warning");
      return;
    }
    notify(result?.reason ?? "Achievement claim failed.", "error");
    return;
  }

  emit("achievement:claimed", {
    achievementId: result.achievement.id,
    vbReward: result.vbReward,
    chipsReward: result.chipsReward,
    ts: Date.now()
  });
  saveState({ touchSaveTimestamp: false, reason: "achievement-claim" });
  notify(
    `Claimed ${result.achievement.name} (+${formatNumber(result.vbReward)} VB, +${formatNumber(result.chipsReward)} Chips)`,
    "success"
  );
}

function prestige() {
  const state = getState();
  const preview = getPrestigePreview(state);
  if (!preview.unlocked) {
    notify(`Reach level ${PRESTIGE_CONFIG.unlockLevel} to prestige.`, "error");
    return;
  }

  const message = [
    `Current Level: ${formatNumber(preview.level)}`,
    `You will gain: +${formatNumber(preview.pointsGained)} Prestige Point(s)`,
    `XP Multiplier: x${formatNumber(preview.currentXpMultiplier)} -> x${formatNumber(preview.nextXpMultiplier)}`,
    "",
    "This resets:",
    "- Level and current XP",
    "- Non-prestige upgrades (Money/Discount/Offline/Max Bet/XP Boost)",
    "- Shop discount stack and derived rates",
    "",
    "This keeps:",
    "- V-Bucks and Chips",
    "- Inventory items",
    "- Achievements",
    "- Prestige count, points, and prestige upgrades"
  ].join("\n");

  emit("modal:confirm", {
    title: "Confirm Prestige",
    message,
    confirmLabel: "Prestige Now",
    cancelLabel: "Cancel",
    onConfirm: () => {
      let result = null;
      const nowMs = Date.now();

      updateState((next) => {
        result = applyPrestigeResetInState(next, nowMs);
      });

      if (!result?.ok) {
        notify(result?.reason ?? "Prestige failed.", "error");
        return;
      }

      saveState({ touchSaveTimestamp: false, reason: "prestige" });
      notify(
        `Prestiged! +${formatNumber(result.pointsGained)} Prestige Points, XP Mult now x${formatNumber(result.newXpMultiplier)}`,
        "success"
      );
    }
  });
}

function clickVBuck() {
  const nowMs = Date.now();
  trackClick(nowMs);

  const state = getState();
  if (state.settings.sound) {
    resumeAudioContext().catch(() => {});
    playUiClickBlip(state.settings.soundVolume);
  }

  let gain = 0;
  updateState((next) => {
    gain = safeNumber(next.rates.vbPerClick, 0);
    next.currencies.vb += gain;
    next.stats.totalClicks += 1;
    awardXp(next, 1, "click");
  });

  saveState({ touchSaveTimestamp: false, reason: "click" });
  emit("earn:click", {
    amount: gain,
    ts: nowMs,
    animationsEnabled: Boolean(getState().settings.animations)
  });
}

function updateSetting(key, value) {
  updateState((state) => {
    if (!(key in state.settings)) {
      return;
    }

    if (key === "autoSellThreshold") {
      state.settings[key] = Math.max(0, toFiniteNumber(value, 0));
      return;
    }

    if (key === "soundVolume") {
      state.settings.soundVolume = clamp(toFiniteNumber(value, state.settings.soundVolume), 0, 1);
      return;
    }

    if (key === "autoOpenIntervalMs") {
      state.settings.autoOpenIntervalMs = Math.max(200, Math.min(5000, Math.floor(toFiniteNumber(value, 1200))));
      return;
    }

    if (key === "autoOpenChestId") {
      state.settings.autoOpenChestId = String(value ?? "standard");
      return;
    }

    if (key === "reduceMotion") {
      state.settings.reduceMotion = Boolean(value);
      if (state.settings.reduceMotion) {
        state.settings.animations = false;
      }
      return;
    }

    state.settings[key] = Boolean(value);
  });
  saveState({ touchSaveTimestamp: false, reason: "settings-change" });
  syncAutoOpenController();
}

function applyAutoSellNow() {
  const state = getState();
  const threshold = Math.max(0, safeNumber(state.settings.autoSellThreshold, 0));
  if (threshold <= 0) {
    notify("Set Auto Sell threshold above 0 first.", "warning");
    return;
  }

  let sold = null;
  updateState((next) => {
    sold = bulkSellBelowInState(next, threshold + Number.EPSILON, Date.now());
  });

  if (!sold || sold.count <= 0) {
    notify("No active items qualify for Auto Sell.", "info");
    return;
  }

  saveState({ touchSaveTimestamp: false, reason: "auto-sell-apply-now" });
  notify(`Auto Sell applied: sold ${sold.count} item(s) for +${formatNumber(sold.totalGainVB)} VB`, "success");
}

function toggleAutoOpen() {
  const enabled = !Boolean(getState().settings.autoOpenEnabled);
  updateSetting("autoOpenEnabled", enabled);
  notify(enabled ? "Auto Open enabled." : "Auto Open disabled.", "info");
}

function testSound() {
  const state = getState();
  if (!state.settings.sound) {
    notify("Sound is off", "warning");
    return;
  }

  resumeAudioContext().catch(() => {});
  playUiTestBlip(state.settings.soundVolume);
}

function qaGiveMillionVB() {
  updateState((state) => {
    state.currencies.vb += 1_000_000;
  });
  saveState({ touchSaveTimestamp: false, reason: "qa-give-vb" });
  notify("QA: Added 1,000,000 VB.", "success");
}

function qaGiveMillionChips() {
  updateState((state) => {
    state.currencies.chips += 1_000_000;
  });
  saveState({ touchSaveTimestamp: false, reason: "qa-give-chips" });
  notify("QA: Added 1,000,000 chips.", "success");
}

function qaGiveTenEachChest() {
  updateState((state) => {
    for (const chestId of CHEST_IDS) {
      adjustOwnedChestCount(state, chestId, 10);
    }
  });
  saveState({ touchSaveTimestamp: false, reason: "qa-give-chests" });
  notify("QA: Added 10 of each chest type.", "success");
}

async function qaOpen50StandardChestsQuickly() {
  if (runtime.qaOpenBurstRunning) {
    notify("QA chest burst is already running.", "warning");
    return;
  }

  runtime.qaOpenBurstRunning = true;
  let opened = 0;
  try {
    for (let index = 0; index < 50; index += 1) {
      const success = openOwnedChestImmediate("standard", { skipSave: true });
      if (!success) {
        break;
      }
      opened += 1;
      if (index % 5 === 4) {
        await new Promise((resolve) => setTimeout(resolve, 0));
      }
    }
  } finally {
    runtime.qaOpenBurstRunning = false;
  }

  if (opened <= 0) {
    notify("QA: No standard chests available to open.", "warning");
    return;
  }

  saveState({ touchSaveTimestamp: false, reason: "qa-open-50-standard" });
  notify(`QA: Opened ${opened} standard chest${opened === 1 ? "" : "s"} quickly.`, "success");
}

function qaSimulate8hOffline() {
  const nowMs = Date.now();
  let pending = 0;
  let multiplier = 0;

  updateState((state) => {
    multiplier = computeOfflineMultiplier(state);
    pending = safeNumber(state.rates.vbPerSecond, 0) * OFFLINE_CAP_SECONDS * multiplier;
    state.meta.pendingOfflineVB = Math.max(0, pending);
    state.meta.pendingOfflineSeconds = OFFLINE_CAP_SECONDS;
    state.meta.pendingOfflineMultiplier = multiplier;
    state.meta.lastSeenAt = new Date(nowMs - (OFFLINE_CAP_SECONDS * 1000));
    state.meta.lastTickAt = Math.max(0, nowMs - (OFFLINE_CAP_SECONDS * 1000));
  });
  saveState({ touchSaveTimestamp: false, reason: "qa-simulate-offline-8h" });

  if (runtime.inGame) {
    runtime.inGame = false;
    stopGameSystems();
    showStartScreen();
  }

  refreshLauncherState();
  setOfflinePanel({ amount: pending });
  notify(
    `QA: Simulated 8h offline. Pending offline reward: +${formatNumber(pending)} VB (mult ${formatNumber(multiplier * 100)}%).`,
    "info"
  );
}

async function copySaveJsonToClipboard() {
  try {
    await copySaveToClipboard();
  } catch (error) {
    notify(error.message ?? "Could not copy save.", "error");
  }
}

async function readSaveJsonFromClipboard() {
  return readTextFromClipboard();
}

function restoreBackup() {
  try {
    restoreBackupSave();
  } catch (error) {
    notify(error.message ?? "Could not restore backup.", "error");
    return;
  }

  const integrity = runBootDataIntegrityCheck();
  if (!integrity.ok) {
    return;
  }

  enforceEconomyInvariants("restore-backup");
  loadState();
  syncAutoOpenController();

  if (runtime.inGame) {
    render(getState(), buildEconomyContext(getState()));
  } else {
    refreshLauncherState();
  }

  runSystemAuditChecklist("restore-backup");
}

function collectOfflineEarnings() {
  const loaded = loadState();
  if (!loaded) {
    refreshLauncherState();
    return;
  }

  let collected = 0;
  const nowMs = Date.now();
  updateState((state) => {
    collected = Math.max(0, safeNumber(state.meta.pendingOfflineVB, 0));
    if (collected > 0.0001) {
      state.currencies.vb += collected;
      state.stats.totalOfflineVB += collected;
    }
    state.meta.pendingOfflineVB = 0;
    state.meta.pendingOfflineSeconds = 0;
    state.meta.pendingOfflineMultiplier = 0;
    state.meta.lastSeenAt = new Date(nowMs);
    state.meta.lastTickAt = nowMs;
    state.meta.sessionStartedAt = nowMs;
  });
  saveState({ touchSaveTimestamp: false, reason: "offline-collect" });
  setOfflinePanel({ amount: 0 });
  notify("Offline collected.", "success");

  if (runtime.pendingEntryTab) {
    const targetTab = runtime.pendingEntryTab;
    runtime.pendingEntryTab = null;
    enterGame(targetTab);
    return;
  }

  refreshLauncherState();
}

function dismissOfflineEarnings() {
  const loaded = loadState();
  if (!loaded) {
    refreshLauncherState();
    return;
  }

  const nowMs = Date.now();
  updateState((state) => {
    state.meta.pendingOfflineVB = 0;
    state.meta.pendingOfflineSeconds = 0;
    state.meta.pendingOfflineMultiplier = 0;
    state.meta.lastSeenAt = new Date(nowMs);
    state.meta.lastTickAt = nowMs;
    state.meta.sessionStartedAt = nowMs;
  });
  saveState({ touchSaveTimestamp: false, reason: "offline-dismiss" });
  setOfflinePanel({ amount: 0 });
  notify("Offline dismissed.", "success");

  if (runtime.pendingEntryTab) {
    const targetTab = runtime.pendingEntryTab;
    runtime.pendingEntryTab = null;
    enterGame(targetTab);
    return;
  }

  refreshLauncherState();
}

function ensureStateForGameplay() {
  const loaded = loadState();
  if (loaded) {
    return loaded;
  }

  const fresh = createDefaultState();
  setState(fresh);
  saveState({ updateLastSeen: true, reason: "new-state" });
  return getState();
}

function startGameSystems() {
  if (runtime.systemsStarted) {
    return;
  }

  startEconomyLoop();
  startRenderLoop(() => {
    render(getState(), buildEconomyContext(getState()));
  });
  startAutosave();
  runtime.systemsStarted = true;
  syncAutoOpenController();
}

function stopGameSystems() {
  if (!runtime.systemsStarted) {
    return;
  }

  stopSlotsAutoSpin();
  stopAutoOpenController();
  if (runtime.autoSellToastTimerId !== null) {
    clearTimeout(runtime.autoSellToastTimerId);
    runtime.autoSellToastTimerId = null;
  }
  runtime.autoSellToastBatch = null;
  stopLoops();
  stopAutosave();
  runtime.systemsStarted = false;
}

function markHiddenAndSave(reason) {
  const nowMs = Date.now();
  updateState((state) => {
    state.meta.lastSeenAt = new Date(nowMs);
    state.meta.lastTickAt = nowMs;
    state.meta.sessionStartedAt = nowMs;
  });
  saveState({ touchSaveTimestamp: false, reason });
}

export function enterGame(targetTab = "earn") {
  const chosenTab = TAB_IDS.includes(targetTab) ? targetTab : "earn";
  runtime.pendingEntryTab = null;
  ensureStateForGameplay();
  enforceEconomyInvariants("enter-game");
  startGameSystems();

  const nowMs = Date.now();
  updateState((state) => {
    state.meta.lastSeenAt = new Date(nowMs);
    state.meta.lastTickAt = nowMs;
  });

  setActiveTab(chosenTab);
  openTab(chosenTab);
  showGameScreen();
  runtime.inGame = true;

  saveState({ touchSaveTimestamp: false, reason: "enter-game" });
  render(getState(), buildEconomyContext(getState()));
  runSystemAuditChecklist("enter-game");
}

function continueGame() {
  const loaded = loadState();
  if (!loaded) {
    notify("No valid save is available.", "error");
    refreshLauncherState();
    return;
  }

  const pendingPreview = preparePendingOfflineForLauncher();
  setOfflinePanel({ amount: pendingPreview.offlineVB });

  if (pendingPreview.offlineVB > 0.0001) {
    runtime.pendingEntryTab = "earn";
    notify("Choose Collect or Dismiss for offline earnings.", "info");
    return;
  }

  enterGame("earn");
}

function openSettingsShortcut() {
  const loaded = loadState();
  if (loaded) {
    const pendingPreview = preparePendingOfflineForLauncher();
    setOfflinePanel({ amount: pendingPreview.offlineVB });
    if (pendingPreview.offlineVB > 0.0001) {
      runtime.pendingEntryTab = "settings";
      notify("Choose Collect or Dismiss for offline earnings.", "info");
      return;
    }
  }

  enterGame("settings");
}

function requestNewGameConfirmation() {
  emit("modal:confirm", {
    title: "New Game",
    message: "Start a new game? This will overwrite your current save.",
    confirmLabel: "Start",
    cancelLabel: "Cancel",
    onConfirm: () => {
      runtime.pendingEntryTab = null;
      runtime.clickTimestamps = [];
      runtime.openingByChest.clear();
      setState(createDefaultState());
      saveState({ updateLastSeen: true, reason: "new-game" });
      enterGame("earn");
    }
  });
}

function requestResetSaveConfirmation() {
  emit("modal:confirm", {
    mode: "input",
    title: "Danger: Reset Game",
    message: "Type RESET to delete your save and backup.",
    confirmLabel: "Delete Save",
    cancelLabel: "Cancel",
    inputPlaceholder: "Type RESET",
    validateInput: (value) => {
      if (String(value ?? "").trim() === "RESET") {
        return { ok: true };
      }
      return { ok: false, error: 'Enter exact text: RESET' };
    },
    onConfirm: () => {
      runtime.pendingEntryTab = null;
      runtime.clickTimestamps = [];
      runtime.openingByChest.clear();
      stopAutoOpenController();
      resetSave({ clearBackup: true });
      runtime.inGame = false;
      stopGameSystems();
      showStartScreen();
      refreshLauncherState();
    }
  });
}

function importSaveFromText(rawText, options = {}) {
  const imported = importSave(rawText, { backupCurrent: options.backupCurrent !== false });
  if (!imported) {
    throw new Error("Import failed.");
  }

  const integrity = runBootDataIntegrityCheck();
  if (!integrity.ok) {
    throw new Error("Data integrity validation failed. See blocking report.");
  }

  enforceEconomyInvariants("import");
  loadState();

  if (runtime.inGame) {
    const nowMs = Date.now();
    updateState((state) => {
      state.meta.pendingOfflineVB = 0;
      state.meta.pendingOfflineSeconds = 0;
      state.meta.pendingOfflineMultiplier = 0;
      state.meta.lastSeenAt = new Date(nowMs);
      state.meta.lastTickAt = nowMs;
      state.meta.sessionStartedAt = nowMs;
    });
    saveState({ touchSaveTimestamp: false, reason: "import-in-game" });
    syncAutoOpenController();
    render(getState(), buildEconomyContext(getState()));
    runSystemAuditChecklist("import");
    return;
  }

  const pendingPreview = preparePendingOfflineForLauncher();
  setOfflinePanel({ amount: pendingPreview.offlineVB });
  refreshLauncherState();
  syncAutoOpenController();
  runSystemAuditChecklist("import");
}

function exportSaveToFile() {
  exportSave();
}

function bindRuntimeSubscriptions() {
  if (runtime.subscriptionsBound) {
    return;
  }

  subscribe("economy:tick", () => {
    runAutomation();
  });

  subscribe("save:saved", (payload) => {
    if (payload?.reason === "autosave") {
      enforceEconomyInvariants("autosave");
    }
  });

  document.addEventListener("visibilitychange", () => {
    if (!runtime.inGame) {
      return;
    }
    if (document.visibilityState === "hidden") {
      stopAutoOpenController();
      markHiddenAndSave("lifecycle-hidden");
      return;
    }
    updateState((state) => {
      state.meta.sessionStartedAt = Date.now();
    });
    syncAutoOpenController();
  });

  window.addEventListener("beforeunload", () => {
    if (runtime.inGame) {
      markHiddenAndSave("lifecycle-unload");
    }
  });

  runtime.subscriptionsBound = true;
}

export function boot() {
  const integrity = runBootDataIntegrityCheck();
  if (!integrity.ok) {
    return;
  }

  initUI({
    continueGame,
    requestNewGameConfirmation,
    importSave: importSaveFromText,
    exportSave: exportSaveToFile,
    copySaveToClipboard: copySaveJsonToClipboard,
    readClipboardText: readSaveJsonFromClipboard,
    restoreBackup,
    requestResetSaveConfirmation,
    openSettingsShortcut,
    collectOfflineEarnings,
    dismissOfflineEarnings,
    clickVBuck,
    buyChest,
    openOwnedChest,
    openChest,
    keepRevealedItem,
    sellRevealedItem,
    convertRevealedItem,
    sellInventoryItem,
    convertInventoryItem,
    updateInventorySort,
    toggleInventoryDirection,
    changeInventoryPage,
    setInventoryPage,
    setInventoryMultiSelectEnabled,
    setInventoryItemSelected,
    selectInventoryPage,
    clearInventorySelection,
    requestBulkSellBelow,
    requestBulkSellRarity,
    playCoinflip,
    playSlotsSpin: playSlotsSpinWithSafety,
    toggleSlotsAutoSpin,
    stopSlotsAutoSpin,
    jackpotEnter,
    jackpotStartRound,
    jackpotReset,
    convertSelectedInventoryToChips,
    buyChipPack,
    buyUpgrade,
    claimAchievement,
    prestige,
    updateSetting,
    testSound,
    applyAutoSellNow,
    toggleAutoOpen,
    setActiveTab,
    qaGiveMillionVB,
    qaGiveMillionChips,
    qaGiveTenEachChest,
    qaOpen50StandardChestsQuickly: () => {
      qaOpen50StandardChestsQuickly().catch((error) => {
        notify(error.message ?? "QA chest burst failed.", "error");
      });
    },
    qaSimulate8hOffline
  });

  bindRuntimeSubscriptions();
  showStartScreen();
  refreshLauncherState();
  render(getState(), buildEconomyContext(getState()));
  runSystemAuditChecklist("boot");
}

boot();

```

## File: $file
```js
let audioContext = null;

function getAudioContext() {
  const Context = window.AudioContext || window.webkitAudioContext;
  if (!Context) {
    return null;
  }

  if (!audioContext) {
    audioContext = new Context();
  }

  return audioContext;
}

export async function resumeAudioContext() {
  const ctx = getAudioContext();
  if (!ctx) {
    return null;
  }

  if (ctx.state === "suspended") {
    try {
      await ctx.resume();
    } catch (error) {
      console.warn("AudioContext resume failed:", error);
    }
  }

  return ctx;
}

function createNoiseBuffer(ctx, durationSeconds) {
  const frameCount = Math.max(1, Math.floor(ctx.sampleRate * durationSeconds));
  const buffer = ctx.createBuffer(1, frameCount, ctx.sampleRate);
  const data = buffer.getChannelData(0);

  for (let i = 0; i < frameCount; i += 1) {
    data[i] = (Math.random() * 2 - 1) * 0.9;
  }

  return buffer;
}

export function playChestWhoosh(volume = 1) {
  const ctx = getAudioContext();
  if (!ctx) {
    return;
  }

  if (ctx.state === "suspended") {
    ctx.resume().catch(() => {});
  }

  const now = ctx.currentTime;
  const safeVolume = Math.max(0, Math.min(1, Number(volume) || 0));
  const gainNode = ctx.createGain();
  gainNode.gain.setValueAtTime(0.0001, now);
  gainNode.gain.exponentialRampToValueAtTime(Math.max(0.0001, safeVolume * 0.35), now + 0.045);
  gainNode.gain.exponentialRampToValueAtTime(0.0001, now + 0.48);

  const filter = ctx.createBiquadFilter();
  filter.type = "bandpass";
  filter.frequency.setValueAtTime(1600, now);
  filter.frequency.exponentialRampToValueAtTime(180, now + 0.48);
  filter.Q.setValueAtTime(1.2, now);

  const noise = ctx.createBufferSource();
  noise.buffer = createNoiseBuffer(ctx, 0.52);

  const oscillator = ctx.createOscillator();
  oscillator.type = "triangle";
  oscillator.frequency.setValueAtTime(320, now);
  oscillator.frequency.exponentialRampToValueAtTime(90, now + 0.45);

  const oscGain = ctx.createGain();
  oscGain.gain.setValueAtTime(0.0001, now);
  oscGain.gain.exponentialRampToValueAtTime(Math.max(0.0001, safeVolume * 0.09), now + 0.03);
  oscGain.gain.exponentialRampToValueAtTime(0.0001, now + 0.28);

  noise.connect(filter);
  filter.connect(gainNode);
  gainNode.connect(ctx.destination);

  oscillator.connect(oscGain);
  oscGain.connect(ctx.destination);

  noise.start(now);
  noise.stop(now + 0.52);
  oscillator.start(now);
  oscillator.stop(now + 0.3);
}

export function playRarePing(volume = 1) {
  const ctx = getAudioContext();
  if (!ctx) {
    return;
  }

  if (ctx.state === "suspended") {
    ctx.resume().catch(() => {});
  }

  const now = ctx.currentTime;
  const safeVolume = Math.max(0, Math.min(1, Number(volume) || 0));
  const gainNode = ctx.createGain();
  gainNode.gain.setValueAtTime(0.0001, now);
  gainNode.gain.exponentialRampToValueAtTime(Math.max(0.0001, safeVolume * 0.25), now + 0.02);
  gainNode.gain.exponentialRampToValueAtTime(0.0001, now + 0.24);

  const oscillator = ctx.createOscillator();
  oscillator.type = "sine";
  oscillator.frequency.setValueAtTime(1320, now);
  oscillator.frequency.exponentialRampToValueAtTime(1860, now + 0.18);

  oscillator.connect(gainNode);
  gainNode.connect(ctx.destination);
  oscillator.start(now);
  oscillator.stop(now + 0.24);
}

function playToneSequence(notes, volume = 1) {
  const ctx = getAudioContext();
  if (!ctx) {
    return;
  }

  if (ctx.state === "suspended") {
    ctx.resume().catch(() => {});
  }

  const safeVolume = Math.max(0, Math.min(1, Number(volume) || 0));
  let cursor = ctx.currentTime;
  for (const note of notes) {
    const osc = ctx.createOscillator();
    const gain = ctx.createGain();
    osc.type = note.type ?? "sine";
    osc.frequency.setValueAtTime(note.frequency, cursor);

    gain.gain.setValueAtTime(0.0001, cursor);
    gain.gain.exponentialRampToValueAtTime(Math.max(0.0001, safeVolume * (note.gain ?? 0.2)), cursor + 0.01);
    gain.gain.exponentialRampToValueAtTime(0.0001, cursor + note.duration);

    osc.connect(gain);
    gain.connect(ctx.destination);
    osc.start(cursor);
    osc.stop(cursor + note.duration);
    cursor += note.duration * 0.9;
  }
}

export function playCasinoFlip(volume = 1) {
  playToneSequence([
    { frequency: 540, duration: 0.07, type: "square", gain: 0.12 },
    { frequency: 780, duration: 0.08, type: "triangle", gain: 0.1 }
  ], volume);
}

export function playCasinoWin(volume = 1) {
  playToneSequence([
    { frequency: 880, duration: 0.1, type: "sine", gain: 0.2 },
    { frequency: 1320, duration: 0.12, type: "sine", gain: 0.22 },
    { frequency: 1760, duration: 0.13, type: "sine", gain: 0.24 }
  ], volume);
}

export function playCasinoLose(volume = 1) {
  playToneSequence([
    { frequency: 220, duration: 0.12, type: "sawtooth", gain: 0.15 },
    { frequency: 140, duration: 0.14, type: "triangle", gain: 0.14 }
  ], volume);
}

export function playSlotsSpin(volume = 1) {
  const ctx = getAudioContext();
  if (!ctx) {
    return;
  }
  if (ctx.state === "suspended") {
    ctx.resume().catch(() => {});
  }

  const now = ctx.currentTime;
  const safeVolume = Math.max(0, Math.min(1, Number(volume) || 0));
  const noise = ctx.createBufferSource();
  noise.buffer = createNoiseBuffer(ctx, 0.35);
  const filter = ctx.createBiquadFilter();
  filter.type = "bandpass";
  filter.frequency.setValueAtTime(950, now);
  filter.frequency.exponentialRampToValueAtTime(260, now + 0.35);
  const gain = ctx.createGain();
  gain.gain.setValueAtTime(0.0001, now);
  gain.gain.exponentialRampToValueAtTime(Math.max(0.0001, safeVolume * 0.2), now + 0.04);
  gain.gain.exponentialRampToValueAtTime(0.0001, now + 0.35);

  noise.connect(filter);
  filter.connect(gain);
  gain.connect(ctx.destination);
  noise.start(now);
  noise.stop(now + 0.35);
}

export function playSlotsWin(volume = 1) {
  playToneSequence([
    { frequency: 660, duration: 0.08, type: "triangle", gain: 0.18 },
    { frequency: 990, duration: 0.09, type: "triangle", gain: 0.2 },
    { frequency: 1320, duration: 0.1, type: "triangle", gain: 0.22 }
  ], volume);
}

export function playSlotsLose(volume = 1) {
  playToneSequence([
    { frequency: 260, duration: 0.06, type: "square", gain: 0.1 }
  ], volume);
}

export function playJackpotSpin(volume = 1) {
  playSlotsSpin(volume);
}

export function playJackpotWin(volume = 1) {
  playToneSequence([
    { frequency: 784, duration: 0.12, type: "sine", gain: 0.2 },
    { frequency: 1046, duration: 0.13, type: "sine", gain: 0.22 },
    { frequency: 1568, duration: 0.15, type: "sine", gain: 0.25 }
  ], volume);
}

export function playJackpotLose(volume = 1) {
  playToneSequence([
    { frequency: 196, duration: 0.12, type: "sawtooth", gain: 0.16 },
    { frequency: 130, duration: 0.12, type: "triangle", gain: 0.14 }
  ], volume);
}

export function playUiTestBlip(volume = 1) {
  playToneSequence([
    { frequency: 720, duration: 0.06, type: "square", gain: 0.12 },
    { frequency: 940, duration: 0.06, type: "triangle", gain: 0.12 }
  ], volume);
}

export function playUiClickBlip(volume = 1) {
  playToneSequence([
    { frequency: 860, duration: 0.045, type: "square", gain: 0.08 }
  ], volume);
}

```

## File: $file
```js
import {
  BASE_CASINO_MAX_BET,
  BASE_VB_PER_CLICK,
  OFFLINE_MULTIPLIER_BASE,
  UPGRADE_BY_ID,
  UPGRADE_CATALOG,
  createUpgradeOwnedDefaults,
  createUpgradeTotalsDefaults
} from "./data.js";
import { buildAchievementDiscountEntries } from "./achievements.js";
import { clamp, safeNumber } from "./utils.js";

function toOwnedLevel(value, maxLevel) {
  const safeMax = Math.max(0, Math.floor(safeNumber(maxLevel, 1)));
  const safeValue = Math.max(0, Math.floor(safeNumber(value, 0)));
  return Math.min(safeMax, safeValue);
}

function applyUpgradeEffectLevel(totals, effect) {
  if (!effect || typeof effect !== "object") {
    return;
  }

  if (effect.type === "add_vb_per_click") {
    totals.clickAdd += Math.max(0, safeNumber(effect.amount, 0));
    return;
  }

  if (effect.type === "discount_pct") {
    const pct = clamp(safeNumber(effect.pct, 0), 0, 0.95);
    totals.discountMult *= (1 - pct);
    return;
  }

  if (effect.type === "offline_bonus_pct") {
    const pct = Math.max(0, safeNumber(effect.pct, 0));
    totals.offlineProduct *= (1 + pct);
    return;
  }

  if (effect.type === "xp_multiplier") {
    const mult = Math.max(0, safeNumber(effect.mult, 1));
    totals.xpMult *= mult;
    return;
  }

  if (effect.type === "max_bet_multiplier") {
    const mult = Math.max(1, safeNumber(effect.mult, 2));
    totals.maxBet *= mult;
    return;
  }

  if (effect.type === "prestige_bonus") {
    totals.clickAdd += Math.max(0, safeNumber(effect.clickAdd, 0));
    totals.xpMult *= Math.max(0, safeNumber(effect.xpMult, 1));
    totals.offlineProduct *= (1 + Math.max(0, safeNumber(effect.offlineBonusPct, 0)));
  }
}

export function getUpgradeCatalog() {
  return UPGRADE_CATALOG.slice().sort((a, b) => a.sortIndex - b.sortIndex);
}

export function getUpgradeById(upgradeId) {
  return UPGRADE_BY_ID[String(upgradeId ?? "").trim()] ?? null;
}

export function getOwnedUpgradeLevel(state, upgradeId) {
  const upgrade = getUpgradeById(upgradeId);
  if (!upgrade) {
    return 0;
  }
  return toOwnedLevel(state?.upgrades?.owned?.[upgrade.id], upgrade.maxLevel);
}

export function computeUpgradeTotals(state) {
  const totals = {
    clickAdd: 0,
    discountMult: 1,
    offlineProduct: 1,
    xpMult: 1,
    maxBet: BASE_CASINO_MAX_BET
  };

  for (const upgrade of getUpgradeCatalog()) {
    const ownedLevel = getOwnedUpgradeLevel(state, upgrade.id);
    for (let i = 0; i < ownedLevel; i += 1) {
      applyUpgradeEffectLevel(totals, upgrade.effect);
    }
  }

  return {
    clickAdd: Math.max(0, totals.clickAdd),
    discountMult: Math.max(0, totals.discountMult),
    offlineMult: clamp(OFFLINE_MULTIPLIER_BASE * totals.offlineProduct, 0, 1),
    xpMult: Math.max(0, totals.xpMult),
    maxBet: Math.max(1, Math.floor(totals.maxBet))
  };
}

export function buildShopDiscountsFromUpgrades(state) {
  const discounts = [];

  for (const upgrade of getUpgradeCatalog()) {
    if (upgrade.category !== "shop_discount") {
      continue;
    }
    const ownedLevel = getOwnedUpgradeLevel(state, upgrade.id);
    const pct = clamp(safeNumber(upgrade.effect?.pct, 0), 0, 0.95);
    for (let i = 0; i < ownedLevel; i += 1) {
      discounts.push({
        id: ownedLevel > 1 ? `${upgrade.id}:${i + 1}` : upgrade.id,
        pct
      });
    }
  }

  return discounts;
}

export function applyDerivedUpgrades(state) {
  if (!state || typeof state !== "object") {
    return;
  }

  if (!state.upgrades || typeof state.upgrades !== "object" || Array.isArray(state.upgrades)) {
    state.upgrades = {
      owned: createUpgradeOwnedDefaults(),
      totals: createUpgradeTotalsDefaults()
    };
  }

  if (!state.upgrades.owned || typeof state.upgrades.owned !== "object" || Array.isArray(state.upgrades.owned)) {
    state.upgrades.owned = createUpgradeOwnedDefaults();
  }

  const sanitizedOwned = createUpgradeOwnedDefaults();
  for (const upgrade of getUpgradeCatalog()) {
    sanitizedOwned[upgrade.id] = toOwnedLevel(state.upgrades.owned[upgrade.id], upgrade.maxLevel);
  }
  state.upgrades.owned = sanitizedOwned;

  const totals = computeUpgradeTotals(state);
  const achievementBonuses = state?.achievements?.bonuses ?? {};
  const achievementClickMult = Math.max(0, safeNumber(achievementBonuses.clickMult, 1));
  const achievementVbpsMult = Math.max(0, safeNumber(achievementBonuses.vbpsMult, 1));
  state.upgrades.totals = {
    clickAdd: totals.clickAdd,
    discountMult: totals.discountMult,
    offlineMult: totals.offlineMult,
    xpMult: totals.xpMult,
    maxBet: totals.maxBet
  };

  const baseVbPerSecond = Math.max(
    0,
    safeNumber(state.rates?.baseVbPerSecond, state.rates?.vbPerSecond)
  );
  state.rates.baseVbPerSecond = baseVbPerSecond;
  state.rates.vbPerClick = (BASE_VB_PER_CLICK + totals.clickAdd) * achievementClickMult;
  state.rates.vbPerSecond = baseVbPerSecond * achievementVbpsMult;
  state.casino.maxBet = totals.maxBet;
  state.shop.discounts = [
    ...buildShopDiscountsFromUpgrades(state),
    ...buildAchievementDiscountEntries(state)
  ];
}

export function getUpgradeFailureReason(state, upgrade) {
  if (!upgrade) {
    return "Upgrade not found.";
  }

  if (upgrade.category === "prestige" && Math.max(0, Math.floor(safeNumber(state?.prestige?.count, 0))) <= 0) {
    return "Requires Prestige";
  }

  const ownedLevel = getOwnedUpgradeLevel(state, upgrade.id);
  if (ownedLevel >= upgrade.maxLevel) {
    return "Maxed";
  }

  const level = Math.max(1, Math.floor(safeNumber(state?.xp?.level, 1)));
  if (level < upgrade.requiredLevel) {
    return `Need Level ${upgrade.requiredLevel}`;
  }

  if (safeNumber(state?.currencies?.vb, 0) < safeNumber(upgrade.costVB, 0)) {
    return "Not enough VB";
  }

  return "";
}

export function formatUpgradeEffectText(upgrade) {
  if (!upgrade || !upgrade.effect || typeof upgrade.effect !== "object") {
    return "No effect";
  }

  const effect = upgrade.effect;
  if (effect.type === "add_vb_per_click") {
    return `+${safeNumber(effect.amount, 0)} VB/click`;
  }
  if (effect.type === "discount_pct") {
    return `-${(safeNumber(effect.pct, 0) * 100).toFixed(3).replace(/0+$/, "").replace(/\.$/, "")}% shop prices`;
  }
  if (effect.type === "offline_bonus_pct") {
    return `+${(safeNumber(effect.pct, 0) * 100).toFixed(3).replace(/0+$/, "").replace(/\.$/, "")}% offline multiplier`;
  }
  if (effect.type === "max_bet_multiplier") {
    return `x${safeNumber(effect.mult, 2)} max bet`;
  }
  if (effect.type === "xp_multiplier") {
    return `x${safeNumber(effect.mult, 1).toFixed(3).replace(/0+$/, "").replace(/\.$/, "")} XP`;
  }
  if (effect.type === "prestige_bonus") {
    const clickAdd = safeNumber(effect.clickAdd, 0);
    const xpMult = safeNumber(effect.xpMult, 1);
    const offlinePct = safeNumber(effect.offlineBonusPct, 0) * 100;
    return `+${clickAdd} VB/click, x${xpMult.toFixed(3).replace(/0+$/, "").replace(/\.$/, "")} XP, +${offlinePct.toFixed(2).replace(/0+$/, "").replace(/\.$/, "")}% offline`;
  }

  return "No effect";
}

export function purchaseUpgradeInState(state, upgradeId, nowMs = Date.now()) {
  const upgrade = getUpgradeById(upgradeId);
  if (!upgrade) {
    return { ok: false, reason: "Upgrade not found." };
  }

  const failureReason = getUpgradeFailureReason(state, upgrade);
  if (failureReason) {
    return { ok: false, reason: failureReason, upgrade };
  }

  const currentLevel = getOwnedUpgradeLevel(state, upgrade.id);
  const costVB = Math.max(0, safeNumber(upgrade.costVB, 0));
  state.currencies.vb -= costVB;
  state.stats.totalVBSpent += costVB;

  state.upgrades.owned[upgrade.id] = currentLevel + 1;

  return {
    ok: true,
    ts: Math.max(0, Math.floor(safeNumber(nowMs, Date.now()))),
    upgrade,
    newLevel: currentLevel + 1,
    maxLevel: upgrade.maxLevel,
    costVB,
    effectText: formatUpgradeEffectText(upgrade)
  };
}

```

## File: $file
```js
import {
  ACHIEVEMENT_CATALOG,
  CHEST_CATALOG,
  CHEST_RARITY_DISTRIBUTIONS,
  RARITIES,
  UPGRADE_CATALOG,
  WEAPON_BASE_VALUES,
  WEAPON_BY_ID,
  WEAPON_CATALOG,
  WEAPON_WEIGHTS_BY_RARITY
} from "./data.js";
import { createDefaultState } from "./state.js";
import { safeNumber } from "./utils.js";

const DISTRIBUTION_TOLERANCE = 1e-6;

function pushError(errors, message) {
  errors.push(String(message));
}

function isFiniteNonNegative(value) {
  const n = Number(value);
  return Number.isFinite(n) && n >= 0;
}

export function validateWeaponCatalogCompleteness(errors = []) {
  const seenWeaponIds = new Set();

  for (const weapon of WEAPON_CATALOG) {
    if (!weapon || typeof weapon !== "object") {
      pushError(errors, "Weapon catalog contains a non-object entry.");
      continue;
    }
    const weaponId = String(weapon.id ?? "").trim();
    if (!weaponId) {
      pushError(errors, "Weapon entry missing id.");
      continue;
    }
    if (seenWeaponIds.has(weaponId)) {
      pushError(errors, `Duplicate weapon id: ${weaponId}`);
    }
    seenWeaponIds.add(weaponId);

    const iconPath = String(weapon.iconPath ?? "").trim();
    if (!iconPath) {
      pushError(errors, `Weapon ${weaponId} is missing iconPath.`);
    }
  }

  for (const rarityMeta of RARITIES) {
    const rarity = rarityMeta.id;
    const weightTable = Array.isArray(WEAPON_WEIGHTS_BY_RARITY[rarity])
      ? WEAPON_WEIGHTS_BY_RARITY[rarity]
      : [];

    if (weightTable.length <= 0) {
      pushError(errors, `Rarity ${rarity} has no weapon weight entries.`);
      continue;
    }

    let totalWeight = 0;
    for (const entry of weightTable) {
      const weaponId = String(entry?.weaponId ?? "").trim();
      if (!weaponId || !WEAPON_BY_ID[weaponId]) {
        pushError(errors, `Rarity ${rarity} weight entry references unknown weapon: ${weaponId || "(empty)"}`);
        continue;
      }
      const weight = safeNumber(entry?.weight, Number.NaN);
      if (!Number.isFinite(weight) || weight <= 0) {
        pushError(errors, `Invalid weight for ${weaponId} in rarity ${rarity}.`);
        continue;
      }
      totalWeight += weight;

      const baseValue = WEAPON_BASE_VALUES[weaponId]?.[rarity];
      if (!isFiniteNonNegative(baseValue)) {
        pushError(errors, `Missing base value for weapon ${weaponId} at rarity ${rarity}.`);
      }
    }

    if (!(totalWeight > 0)) {
      pushError(errors, `Rarity ${rarity} has non-positive total weapon weight.`);
    }
  }

  return errors;
}

export function validateChestDistributions(errors = []) {
  const knownRarities = new Set(RARITIES.map((rarity) => rarity.id));

  for (const chest of CHEST_CATALOG) {
    const chestId = String(chest?.id ?? "").trim();
    if (!chestId) {
      pushError(errors, "Chest catalog contains entry with missing id.");
      continue;
    }

    const distribution = CHEST_RARITY_DISTRIBUTIONS[chestId];
    if (!distribution || typeof distribution !== "object" || Array.isArray(distribution)) {
      pushError(errors, `Chest ${chestId} is missing rarity distribution.`);
      continue;
    }

    let sum = 0;
    for (const [rarity, probabilityValue] of Object.entries(distribution)) {
      if (!knownRarities.has(rarity)) {
        pushError(errors, `Chest ${chestId} distribution has unknown rarity "${rarity}".`);
      }
      const probability = safeNumber(probabilityValue, Number.NaN);
      if (!Number.isFinite(probability)) {
        pushError(errors, `Chest ${chestId} rarity ${rarity} probability is not finite.`);
        continue;
      }
      if (probability < 0) {
        pushError(errors, `Chest ${chestId} rarity ${rarity} probability is negative.`);
      }
      sum += probability;
    }

    if (Math.abs(sum - 1) > DISTRIBUTION_TOLERANCE) {
      pushError(errors, `Chest ${chestId} distribution sum is ${sum.toFixed(8)} (expected 1.0).`);
    }
  }

  return errors;
}

export function validateUpgrades(errors = []) {
  const seenIds = new Set();
  for (const upgrade of UPGRADE_CATALOG) {
    const id = String(upgrade?.id ?? "").trim();
    if (!id) {
      pushError(errors, "Upgrade catalog contains entry with missing id.");
      continue;
    }
    if (seenIds.has(id)) {
      pushError(errors, `Duplicate upgrade id: ${id}`);
    }
    seenIds.add(id);

    const maxLevel = safeNumber(upgrade?.maxLevel, Number.NaN);
    if (!Number.isFinite(maxLevel) || maxLevel < 1) {
      pushError(errors, `Upgrade ${id} has invalid maxLevel.`);
    }
    const costVB = safeNumber(upgrade?.costVB, Number.NaN);
    if (!Number.isFinite(costVB) || costVB < 0) {
      pushError(errors, `Upgrade ${id} has invalid costVB.`);
    }
    const requiredLevel = safeNumber(upgrade?.requiredLevel, Number.NaN);
    if (!Number.isFinite(requiredLevel) || requiredLevel < 1) {
      pushError(errors, `Upgrade ${id} has invalid requiredLevel.`);
    }
  }

  return errors;
}

export function validateAchievements(errors = []) {
  const seenIds = new Set();
  const sampleState = createDefaultState();

  for (const achievement of ACHIEVEMENT_CATALOG) {
    const id = String(achievement?.id ?? "").trim();
    if (!id) {
      pushError(errors, "Achievement catalog contains entry with missing id.");
      continue;
    }
    if (seenIds.has(id)) {
      pushError(errors, `Duplicate achievement id: ${id}`);
    }
    seenIds.add(id);

    const target = safeNumber(achievement?.target, Number.NaN);
    if (!Number.isFinite(target) || target <= 0) {
      pushError(errors, `Achievement ${id} has invalid target.`);
    }

    if (typeof achievement?.progressFn !== "function") {
      pushError(errors, `Achievement ${id} is missing progressFn.`);
      continue;
    }

    try {
      const progress = safeNumber(achievement.progressFn(sampleState), Number.NaN);
      if (!Number.isFinite(progress)) {
        pushError(errors, `Achievement ${id} progressFn returned non-finite value.`);
      }
    } catch (error) {
      pushError(errors, `Achievement ${id} progressFn threw: ${error.message}`);
    }
  }

  return errors;
}

export function runDataIntegrityValidation() {
  const errors = [];
  validateWeaponCatalogCompleteness(errors);
  validateChestDistributions(errors);
  validateUpgrades(errors);
  validateAchievements(errors);

  return {
    ok: errors.length === 0,
    errors
  };
}

export function formatIntegrityErrorMessage(errors, maxItems = 50) {
  const safeErrors = Array.isArray(errors) ? errors.filter(Boolean) : [];
  const visible = safeErrors.slice(0, Math.max(1, Math.floor(safeNumber(maxItems, 50))));
  const header = `Data integrity check failed with ${safeErrors.length} error(s).`;
  const lines = visible.map((error, index) => `${index + 1}. ${error}`);
  if (safeErrors.length > visible.length) {
    lines.push(`...and ${safeErrors.length - visible.length} more.`);
  }
  return [header, "", ...lines].join("\n");
}


```

