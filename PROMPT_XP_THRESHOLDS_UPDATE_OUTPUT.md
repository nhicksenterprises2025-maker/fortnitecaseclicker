# Updated File Tree

```text
src/data.js
src/state.js
src/xp.js
src/ui.js
src/save.js
```

# Full Contents of Modified Files

## src/data.js

```js
import { MAX_LEVEL } from "./config.js";
import { safeNumber } from "./utils.js";

export const OFFLINE_MULTIPLIER_BASE = 0.7;

export const META_DEFAULTS = {
  lastTickAt: 0,
  pendingOfflineVB: 0,
  pendingOfflineSeconds: 0,
  pendingOfflineMultiplier: OFFLINE_MULTIPLIER_BASE,
  clockWarningShownAt: 0,
  migratedXpThresholds_v2: true,
  playtimeMs: 0,
  sessionStartedAt: 0
};

export const STATS_DEFAULTS = {
  totalOfflineVB: 0,
  totalDrops: 0,
  totalChestsBought: 0,
  totalUpgradesBought: 0,
  casinoGamesWon: 0,
  totalVBEarnedLifetime: 0,
  totalWeaponsEarned: 0,
  totalWeaponsSold: 0,
  totalMythicsEarned: 0,
  totalCasinoWagered: 0,
  totalVBFromAchievementRewards: 0,
  totalVBEarnedFromLevelRewards: 0,
  totalVBEarnedFromSales: 0,
  totalChipsFromConversions: 0,
  totalVBConvertedToChips: 0,
  totalChipsFromVBConversion: 0,
  totalConversionsVBToChipsCount: 0,
  totalXPFromClicks: 0,
  totalXPFromChests: 0,
  totalXPFromCasino: 0,
  achievementsClaimedCount: 0,
  totalAchievementVB: 0,
  totalAchievementChips: 0
};

export const PRESTIGE_CONFIG = {
  unlockLevel: MAX_LEVEL,
  xpMultiplierPerPrestige: 1.1,
  basePointsAtUnlock: 1,
  pointsStepLevels: 10
};

export function normalizePrestigeName(nameFromTable) {
  const raw = String(nameFromTable ?? "").trim();
  if (!raw) {
    return "";
  }

  const fixedRoman = raw
    .replace(/\bl\b/g, "I")
    .replace(/\bll\b/g, "II")
    .replace(/\blll\b/g, "III")
    .replace(/\blV\b/g, "IV")
    .replace(/\bIv\b/g, "IV")
    .replace(/\biv\b/g, "IV");

  return fixedRoman;
}

// Canonical cumulative XP thresholds (total XP required to REACH each level).
// Source: revised progression spec + PDFs.
// Notes:
// - Level 17 OCR typo "231.7l" is treated as 231.7k => 231700.
// - The spec includes conflicting late-game values; authoritative final values are:
//   L39 = 78450000 and L40 = 100000000.
export const XP_THRESHOLDS = [
  { level: 1, threshold: 0 },
  { level: 2, threshold: 300 },
  { level: 3, threshold: 800 },
  { level: 4, threshold: 1700 },
  { level: 5, threshold: 4500 },
  { level: 6, threshold: 9000 },
  { level: 7, threshold: 17600 },
  { level: 8, threshold: 23400 },
  { level: 9, threshold: 36700 },
  { level: 10, threshold: 53400 },
  { level: 11, threshold: 67500 },
  { level: 12, threshold: 89300 },
  { level: 13, threshold: 104500 },
  { level: 14, threshold: 124500 },
  { level: 15, threshold: 162700 },
  { level: 16, threshold: 196700 },
  { level: 17, threshold: 231700 },
  { level: 18, threshold: 295600 },
  { level: 19, threshold: 377400 },
  { level: 20, threshold: 510600 },
  { level: 21, threshold: 794500 },
  { level: 22, threshold: 1030000 },
  { level: 23, threshold: 1090000 },
  { level: 24, threshold: 1180000 },
  { level: 25, threshold: 1500000 },
  { level: 26, threshold: 1760000 },
  { level: 27, threshold: 2030000 },
  { level: 28, threshold: 2670000 },
  { level: 29, threshold: 3450000 },
  { level: 30, threshold: 5610000 },
  { level: 31, threshold: 7290000 },
  { level: 32, threshold: 10320000 },
  { level: 33, threshold: 14560000 },
  { level: 34, threshold: 19420000 },
  { level: 35, threshold: 25090000 },
  { level: 36, threshold: 31220000 },
  { level: 37, threshold: 39610000 },
  { level: 38, threshold: 49230000 },
  { level: 39, threshold: 78450000 },
  { level: 40, threshold: 100000000 }
];

// Legacy thresholds used before this migration (v1), kept only to approximate old saves
// that stored in-level XP without a cumulative total.
export const LEGACY_XP_THRESHOLDS_V1 = [
  { level: 1, threshold: 0 },
  { level: 2, threshold: 300 },
  { level: 3, threshold: 800 },
  { level: 4, threshold: 1700 },
  { level: 5, threshold: 4500 },
  { level: 6, threshold: 9000 },
  { level: 7, threshold: 17600 },
  { level: 8, threshold: 23400 },
  { level: 9, threshold: 36700 },
  { level: 10, threshold: 53400 },
  { level: 11, threshold: 67500 },
  { level: 12, threshold: 89300 },
  { level: 13, threshold: 104500 },
  { level: 14, threshold: 124500 },
  { level: 15, threshold: 162700 },
  { level: 16, threshold: 196700 },
  { level: 17, threshold: 231700 },
  { level: 18, threshold: 295600 },
  { level: 19, threshold: 377400 },
  { level: 20, threshold: 510600 },
  { level: 21, threshold: 794500 },
  { level: 22, threshold: 1030000 },
  { level: 23, threshold: 1090000 },
  { level: 24, threshold: 1180000 },
  { level: 25, threshold: 1500000 },
  { level: 26, threshold: 1760000 },
  { level: 27, threshold: 2030000 },
  { level: 28, threshold: 2670000 },
  { level: 29, threshold: 3450000 },
  { level: 30, threshold: 5610000 },
  { level: 31, threshold: 7290000 },
  { level: 32, threshold: 10320000 },
  { level: 33, threshold: 14560000 },
  { level: 34, threshold: 19420000 },
  { level: 35, threshold: 25090000 },
  { level: 36, threshold: 31220000 },
  { level: 37, threshold: 39610000 },
  { level: 38, threshold: 49230000 },
  { level: 39, threshold: 63450000 },
  { level: 40, threshold: 78450000 }
];

export const LEVEL_PROGRESSION_TABLE = [
  { level: 1, xpCap: XP_THRESHOLDS[0].threshold, prestigeName: "Ascendant I", cashRewardVB: 0 },
  { level: 2, xpCap: XP_THRESHOLDS[1].threshold, prestigeName: null, cashRewardVB: 50 },
  { level: 3, xpCap: XP_THRESHOLDS[2].threshold, prestigeName: null, cashRewardVB: 150 },
  { level: 4, xpCap: XP_THRESHOLDS[3].threshold, prestigeName: "Ascendant II", cashRewardVB: 300 },
  { level: 5, xpCap: XP_THRESHOLDS[4].threshold, prestigeName: null, cashRewardVB: 350 },
  { level: 6, xpCap: XP_THRESHOLDS[5].threshold, prestigeName: null, cashRewardVB: 450 },
  { level: 7, xpCap: XP_THRESHOLDS[6].threshold, prestigeName: "Ascendant III", cashRewardVB: 600 },
  { level: 8, xpCap: XP_THRESHOLDS[7].threshold, prestigeName: null, cashRewardVB: 800 },
  { level: 9, xpCap: XP_THRESHOLDS[8].threshold, prestigeName: "Ascendant IV", cashRewardVB: 1000 },
  { level: 10, xpCap: XP_THRESHOLDS[9].threshold, prestigeName: null, cashRewardVB: 1200 },
  { level: 11, xpCap: XP_THRESHOLDS[10].threshold, prestigeName: "Omega I", cashRewardVB: 1500 },
  { level: 12, xpCap: XP_THRESHOLDS[11].threshold, prestigeName: null, cashRewardVB: 2000 },
  { level: 13, xpCap: XP_THRESHOLDS[12].threshold, prestigeName: "Omega II", cashRewardVB: 2500 },
  { level: 14, xpCap: XP_THRESHOLDS[13].threshold, prestigeName: null, cashRewardVB: 3200 },
  { level: 15, xpCap: XP_THRESHOLDS[14].threshold, prestigeName: null, cashRewardVB: 4000 },
  { level: 16, xpCap: XP_THRESHOLDS[15].threshold, prestigeName: null, cashRewardVB: 5000 },
  { level: 17, xpCap: XP_THRESHOLDS[16].threshold, prestigeName: "Omega III", cashRewardVB: 6000 },
  { level: 18, xpCap: XP_THRESHOLDS[17].threshold, prestigeName: null, cashRewardVB: 7200 },
  { level: 19, xpCap: XP_THRESHOLDS[18].threshold, prestigeName: "Omega IV", cashRewardVB: 8500 },
  { level: 20, xpCap: XP_THRESHOLDS[19].threshold, prestigeName: null, cashRewardVB: 10000 },
  { level: 21, xpCap: XP_THRESHOLDS[20].threshold, prestigeName: "Nova I", cashRewardVB: 13000 },
  { level: 22, xpCap: XP_THRESHOLDS[21].threshold, prestigeName: null, cashRewardVB: 16000 },
  { level: 23, xpCap: XP_THRESHOLDS[22].threshold, prestigeName: "Nova II", cashRewardVB: 20000 },
  { level: 24, xpCap: XP_THRESHOLDS[23].threshold, prestigeName: null, cashRewardVB: 25000 },
  { level: 25, xpCap: XP_THRESHOLDS[24].threshold, prestigeName: "Nova III", cashRewardVB: 30000 },
  { level: 26, xpCap: XP_THRESHOLDS[25].threshold, prestigeName: null, cashRewardVB: 37000 },
  { level: 27, xpCap: XP_THRESHOLDS[26].threshold, prestigeName: null, cashRewardVB: 46000 },
  { level: 28, xpCap: XP_THRESHOLDS[27].threshold, prestigeName: "Nova IV", cashRewardVB: 60000 },
  { level: 29, xpCap: XP_THRESHOLDS[28].threshold, prestigeName: null, cashRewardVB: 75000 },
  { level: 30, xpCap: XP_THRESHOLDS[29].threshold, prestigeName: null, cashRewardVB: 91000 },
  { level: 31, xpCap: XP_THRESHOLDS[30].threshold, prestigeName: "Celestial I", cashRewardVB: 123000 },
  { level: 32, xpCap: XP_THRESHOLDS[31].threshold, prestigeName: null, cashRewardVB: 156000 },
  { level: 33, xpCap: XP_THRESHOLDS[32].threshold, prestigeName: "Celestial II", cashRewardVB: 200000 },
  { level: 34, xpCap: XP_THRESHOLDS[33].threshold, prestigeName: null, cashRewardVB: 260000 },
  { level: 35, xpCap: XP_THRESHOLDS[34].threshold, prestigeName: null, cashRewardVB: 400000 },
  { level: 36, xpCap: XP_THRESHOLDS[35].threshold, prestigeName: "Celestial III", cashRewardVB: 500000 },
  { level: 37, xpCap: XP_THRESHOLDS[36].threshold, prestigeName: null, cashRewardVB: 620000 },
  { level: 38, xpCap: XP_THRESHOLDS[37].threshold, prestigeName: null, cashRewardVB: 750000 },
  { level: 39, xpCap: XP_THRESHOLDS[38].threshold, prestigeName: null, cashRewardVB: 880000 },
  { level: 40, xpCap: XP_THRESHOLDS[39].threshold, prestigeName: "The Last Ascension", cashRewardVB: 1000000 }
];

export const LEVEL_TABLE_BY_LEVEL = LEVEL_PROGRESSION_TABLE.reduce((acc, entry) => {
  acc[entry.level] = {
    ...entry,
    prestigeName: entry.prestigeName ? normalizePrestigeName(entry.prestigeName) : null
  };
  return acc;
}, {});

export const PRESTIGE_MILESTONE_LEVELS = LEVEL_PROGRESSION_TABLE
  .filter((entry) => Boolean(entry.prestigeName))
  .map((entry) => ({
    level: entry.level,
    prestigeName: normalizePrestigeName(entry.prestigeName)
  }));

export const MAX_LEVEL_XP_CAP = LEVEL_PROGRESSION_TABLE[MAX_LEVEL - 1]?.xpCap ?? 100000000;

export function getLevelThresholdToReach(level) {
  const safeLevel = Math.max(1, Math.min(MAX_LEVEL, Math.floor(Number(level) || 1)));
  const source = LEVEL_TABLE_BY_LEVEL[safeLevel];
  return source ? source.xpCap : MAX_LEVEL_XP_CAP;
}

export function getLegacyLevelThresholdV1(level) {
  const safeLevel = Math.max(1, Math.min(MAX_LEVEL, Math.floor(Number(level) || 1)));
  const source = LEGACY_XP_THRESHOLDS_V1[safeLevel - 1];
  return source ? source.threshold : LEGACY_XP_THRESHOLDS_V1[LEGACY_XP_THRESHOLDS_V1.length - 1].threshold;
}

export function getLevelEntry(level) {
  const safeLevel = Math.max(1, Math.min(MAX_LEVEL, Math.floor(Number(level) || 1)));
  return LEVEL_TABLE_BY_LEVEL[safeLevel] ?? LEVEL_TABLE_BY_LEVEL[1];
}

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
  { id: "bandages", name: "Bandages", payoutMultiplier: 2, probability: 0.131, symbol: "??" },
  { id: "mini_shield", name: "Mini Shield", payoutMultiplier: 3, probability: 0.089, symbol: "??" },
  { id: "big_pots", name: "Big Pots", payoutMultiplier: 5, probability: 0.056, symbol: "???" },
  { id: "medkits", name: "Medkits", payoutMultiplier: 8, probability: 0.032, symbol: "??" },
  { id: "slurp_juice", name: "Slurp Juice", payoutMultiplier: 10, probability: 0.015, symbol: "??" },
  { id: "chug_splash", name: "Chug Splash", payoutMultiplier: 12, probability: 0.008, symbol: "??" },
  { id: "floppers", name: "Floppers", payoutMultiplier: 15, probability: 0.005, symbol: "??" },
  { id: "slurpfish", name: "Slurpfish", payoutMultiplier: 20, probability: 0.001, symbol: "??" },
  { id: "chug_jugs", name: "Chug Jugs", payoutMultiplier: 30, probability: 0.0001, symbol: "??" },
  { id: "mythic_mushroom", name: "Mythic Mushroom", payoutMultiplier: 100, probability: 0.00001, symbol: "??" },
  { id: "no_match", name: "No Match", payoutMultiplier: 0, probability: 0.66289, symbol: "?" }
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
const CORE_CHEST_RARITY_DISTRIBUTIONS = {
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
  })
};

const PRESTIGE_CHEST_IMAGE_BY_NAME = {
  "Ascendant I": "assets/chests/ascendant1.png",
  "Ascendant II": "assets/chests/ascendant2.png",
  "Ascendant III": "assets/chests/ascendant3.png",
  "Ascendant IV": "assets/chests/ascendant4.png",
  "Omega I": "assets/chests/omega1.png",
  "Omega II": "assets/chests/omega2.png",
  "Omega III": "assets/chests/omega3.png",
  "Omega IV": "assets/chests/omega4.png",
  "Nova I": "assets/chests/nova1.png",
  "Nova II": "assets/chests/nova2.png",
  "Nova III": "assets/chests/nova3.png",
  "Nova IV": "assets/chests/nova4.png",
  "Celestial I": "assets/chests/celestial1.png",
  "Celestial II": "assets/chests/celestial2.png",
  "Celestial III": "assets/chests/celestial3.png",
  "The Last Ascension": "assets/chests/the-last-acension.png"
};

function prestigeNameToIdSuffix(name) {
  return String(name ?? "")
    .toLowerCase()
    .replace(/[^a-z0-9]+/g, "_")
    .replace(/^_+|_+$/g, "");
}

function roundToNearestTenCeil(value) {
  return Math.ceil(safeNumber(value, 0) / 10) * 10;
}

function createPrestigeTierDistribution(tierIndex) {
  const index = Math.max(1, Math.floor(safeNumber(tierIndex, 1)));
  const steps = index - 1;
  const common = Math.max(0, 0.3 - (0.01 * steps));
  const uncommon = Math.max(0, 0.3 - (0.005 * steps));
  const epic = 0.12 + (0.0075 * steps);
  const legendary = 0.07 + (0.0045 * steps);
  const mythic = 0.01 + (0.003 * steps);
  return normalizeDistribution({
    common,
    uncommon,
    rare: 0.2,
    epic,
    legendary,
    mythic
  });
}

export const PRESTIGE_CHEST_TIERS = PRESTIGE_MILESTONE_LEVELS.map((milestone, index) => {
  const tierIndex = index + 1;
  const chestId = `prestige_${prestigeNameToIdSuffix(milestone.prestigeName)}`;
  const basePriceVB = roundToNearestTenCeil(10000 * (1.6 ** (tierIndex - 1)));
  const cooldownSeconds = 300 + (tierIndex * 30);

  return {
    id: chestId,
    tierIndex,
    family: "prestige",
    name: `${milestone.prestigeName} Chest`,
    description: `Unlocked at Level ${milestone.level} (${milestone.prestigeName}).`,
    basePriceVB,
    cooldownSeconds,
    rarityPool: ["common", "uncommon", "rare", "epic", "legendary", "mythic"],
    imagePath: PRESTIGE_CHEST_IMAGE_BY_NAME[milestone.prestigeName] ?? "assets/chests/prestige-chest.png",
    unlockLevel: milestone.level,
    unlockMilestoneName: milestone.prestigeName
  };
});

export const PRESTIGE_MILESTONE_TO_CHEST_ID = PRESTIGE_CHEST_TIERS.reduce((acc, tier) => {
  acc[tier.unlockMilestoneName] = tier.id;
  return acc;
}, {});

export const PRESTIGE_CHEST_ID_TO_MILESTONE = PRESTIGE_CHEST_TIERS.reduce((acc, tier) => {
  acc[tier.id] = {
    level: tier.unlockLevel,
    prestigeName: tier.unlockMilestoneName
  };
  return acc;
}, {});

const CORE_CHEST_CATALOG = [
  {
    id: "standard",
    family: "core",
    name: "Standard Chest",
    description: "Balanced chest with common to rare drops.",
    basePriceVB: 175,
    cooldownSeconds: 30,
    rarityPool: ["common", "uncommon", "rare"],
    imagePath: "assets/chests/standard-chest.png"
  },
  {
    id: "rare",
    family: "core",
    name: "Rare Chest",
    description: "High-end chest focused on rare to legendary rewards.",
    basePriceVB: 1000,
    cooldownSeconds: 60,
    rarityPool: ["rare", "epic", "legendary"],
    imagePath: "assets/chests/rare-chest.png"
  },
  {
    id: "freezer",
    family: "core",
    name: "Freezer Chest",
    description: "Fast-cooldown chest focused on common and uncommon drops.",
    basePriceVB: 80,
    cooldownSeconds: 15,
    rarityPool: ["common", "uncommon"],
    imagePath: "assets/chests/freezer.png"
  },
  {
    id: "henchmen",
    family: "core",
    name: "Henchmen Chest",
    description: "Security-grade chest spanning uncommon through mythic.",
    basePriceVB: 400,
    cooldownSeconds: 300,
    rarityPool: ["uncommon", "rare", "epic", "legendary", "mythic"],
    imagePath: "assets/chests/henchmen-chest.png"
  },
  {
    id: "block",
    family: "core",
    name: "Block Chest",
    description: "Late-game chest with epic+ rarity rates.",
    basePriceVB: 2500,
    cooldownSeconds: 600,
    rarityPool: ["epic", "legendary", "mythic"],
    imagePath: "assets/chests/block-chest.png"
  }
];

export const CHEST_CATALOG = [
  ...CORE_CHEST_CATALOG,
  ...PRESTIGE_CHEST_TIERS
];

export const CHEST_RARITY_DISTRIBUTIONS = CHEST_CATALOG.reduce((acc, chest) => {
  if (chest.family === "prestige") {
    acc[chest.id] = createPrestigeTierDistribution(chest.tierIndex);
  } else {
    acc[chest.id] = CORE_CHEST_RARITY_DISTRIBUTIONS[chest.id];
  }
  return acc;
}, {});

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
  { id: "assault-rifle", name: "Assault Rifle", iconPath: "epic-legendary_assault-rifle.png" },
  { id: "pump-shotgun", name: "Pump Shotgun", iconPath: "usethis-tacshotty.png" },
  { id: "tactical-shotgun", name: "Tactical Shotgun", iconPath: "tactical-shotgun.png" },
  { id: "burst-assault-rifle", name: "Burst Assault Rifle", iconPath: "burst-assault-rifle.png" },
  { id: "scoped-assault-rifle", name: "Scoped Assault Rifle", iconPath: "scoped_ar.png" },
  { id: "heavy-shotgun", name: "Heavy Shotgun", iconPath: "heavy_shotgun.png" },
  { id: "submachine-gun", name: "Submachine Gun", iconPath: "submachine-gun.png" },
  { id: "suppressed-submachine-gun", name: "Suppressed Submachine Gun", iconPath: "suppressed-smg.png" },
  { id: "burst-smg", name: "Burst SMG", iconPath: "burst-smg.png" },
  { id: "pistol", name: "Pistol", iconPath: "pistol.png" },
  { id: "suppressed-pistol", name: "Suppressed Pistol", iconPath: "suppressed-pistol.png" },
  { id: "compact-smg", name: "Compact SMG", iconPath: "compact-smg.png" },
  { id: "revolver", name: "Revolver", iconPath: "revolver.png" },
  { id: "hunting-rifle", name: "Hunting Rifle", iconPath: "hunting-rifle.png" },
  { id: "bolt-action-sniper-rifle", name: "Bolt-Action Sniper Rifle", iconPath: "bolt-action-sniper-rifle.png" },
  { id: "heavy-sniper-rifle", name: "Heavy Sniper Rifle", iconPath: "heavy_sniper.png" },
  { id: "semi-auto-sniper-rifle", name: "Semi-Auto Sniper Rifle", iconPath: "semi-auto-sniper.png" },
  { id: "suppressed-sniper-rifle", name: "Suppressed Sniper Rifle", iconPath: "suppressed-sniper.png" },
  { id: "rocket-launcher", name: "Rocket Launcher", iconPath: "rocket-launcher.png" },
  { id: "grenade-launcher", name: "Grenade Launcher", iconPath: "grenade-launcher.png" },
  { id: "light-machine-gun", name: "Light Machine Gun", iconPath: "lmg.png" },
  { id: "mini-gun", name: "Mini Gun", iconPath: "mini-gun.png" },
  { id: "hand-cannon", name: "Hand Cannon", iconPath: "hand_cannon.png" }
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

// Source: Full FNCC Stats sheet, "Gun Hidden Rank ... Standard % / Rare Chest % /
// Freezer % / Henchmen % / Block %" table + The Last Ascension mythic block.
// Values are stored as relative weights from the sheet percentages.
export const CHEST_WEAPON_DROP_WEIGHTS = {
  standard: {
    "assault-rifle": 4.18,
    "heavy-shotgun": 4.72,
    "bolt-action-sniper-rifle": 4.46,
    "rocket-launcher": 4.19,
    "hand-cannon": 3.92,
    "pump-shotgun": 3.39,
    "tactical-shotgun": 2.93,
    "semi-auto-sniper-rifle": 2.67,
    "submachine-gun": 2.41,
    "suppressed-pistol": 2.14,
    "burst-assault-rifle": 1.88,
    revolver: 1.34,
    "scoped-assault-rifle": 1.07,
    pistol: 0.8,
    "burst-smg": 0.54
  },
  rare: {
    "assault-rifle": 2.97,
    "mini-gun": 1.05,
    "compact-smg": 10.5,
    "heavy-shotgun": 3.17,
    "bolt-action-sniper-rifle": 3.05,
    "rocket-launcher": 2.92,
    "hand-cannon": 2.78,
    "suppressed-sniper-rifle": 3.38,
    "pump-shotgun": 2.51,
    "grenade-launcher": 3.15,
    "tactical-shotgun": 2.3,
    "semi-auto-sniper-rifle": 2.12,
    "submachine-gun": 2.02,
    "suppressed-pistol": 1.92,
    "burst-assault-rifle": 1.83,
    "light-machine-gun": 2.45,
    revolver: 1.63,
    "scoped-assault-rifle": 1.55,
    pistol: 1.47,
    "burst-smg": 1.4
  },
  freezer: {
    "assault-rifle": 4.86,
    "heavy-shotgun": 5.49,
    "bolt-action-sniper-rifle": 5.19,
    "rocket-launcher": 4.87,
    "hand-cannon": 4.55,
    "pump-shotgun": 3.94,
    "tactical-shotgun": 3.4,
    "semi-auto-sniper-rifle": 3.1,
    "submachine-gun": 2.79,
    "suppressed-pistol": 2.48,
    "burst-assault-rifle": 2.18,
    revolver: 1.55,
    "scoped-assault-rifle": 1.24,
    pistol: 0.93,
    "burst-smg": 0.62
  },
  henchmen: {
    "heavy-sniper-rifle": 0.07,
    "suppressed-submachine-gun": 0.07,
    "hunting-rifle": 0.06,
    "assault-rifle": 2.04,
    "mini-gun": 0.27,
    "compact-smg": 0.55,
    "heavy-shotgun": 2.18,
    "bolt-action-sniper-rifle": 2.11,
    "rocket-launcher": 2.03,
    "hand-cannon": 1.95,
    "suppressed-sniper-rifle": 0.91,
    "pump-shotgun": 1.74,
    "grenade-launcher": 0.84,
    "tactical-shotgun": 1.59,
    "semi-auto-sniper-rifle": 1.5,
    "submachine-gun": 1.42,
    "suppressed-pistol": 1.33,
    "burst-assault-rifle": 1.25,
    "light-machine-gun": 0.73,
    revolver: 1.05,
    "scoped-assault-rifle": 0.97,
    pistol: 0.89,
    "burst-smg": 0.8
  },
  block: {
    "heavy-sniper-rifle": 0.25,
    "suppressed-submachine-gun": 0.25,
    "hunting-rifle": 0.23,
    "assault-rifle": 0.68,
    "mini-gun": 0.9,
    "compact-smg": 4.65,
    "heavy-shotgun": 0.73,
    "bolt-action-sniper-rifle": 0.71,
    "rocket-launcher": 0.68,
    "hand-cannon": 0.65,
    "suppressed-sniper-rifle": 0.63,
    "pump-shotgun": 0.58,
    "grenade-launcher": 0.58,
    "tactical-shotgun": 0.53,
    "semi-auto-sniper-rifle": 0.5,
    "submachine-gun": 0.48,
    "suppressed-pistol": 0.45,
    "burst-assault-rifle": 0.43,
    revolver: 0.38,
    "scoped-assault-rifle": 0.35,
    pistol: 0.33
  },
  prestige_base: {
    "heavy-sniper-rifle": 26.74,
    "suppressed-submachine-gun": 25.58,
    "hunting-rifle": 24.42,
    "assault-rifle": 23.26
  }
};

for (const tier of PRESTIGE_CHEST_TIERS) {
  CHEST_WEAPON_DROP_WEIGHTS[tier.id] = {
    ...CHEST_WEAPON_DROP_WEIGHTS.prestige_base
  };
}

delete CHEST_WEAPON_DROP_WEIGHTS.prestige_base;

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
  money_per_click: "/assets/ui/vbuck-img-2.o.png",
  shop_discount: "assets/upgrades/shop-discount_upgrade.png",
  offline_income: "assets/upgrades/vbucks-per-sec_upgrade.png",
  max_bet: "assets/upgrades/max-casino-bet_upgrade.png",
  xp_boost: "assets/upgrades/xp-upgrade.png",
  prestige: "assets/chests/prestige-chest.png"
};


function clampUpgradeRequiredLevel(level) {
  const safe = Math.max(1, Math.floor(Number(level) || 1));
  // Stats sheet includes some late-chain requirement values above this build's
  // hard cap. We clamp to MAX_LEVEL so UI and gating remain valid in-game.
  return Math.min(safe, MAX_LEVEL);
}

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
  requiredLevel: clampUpgradeRequiredLevel(requiredLevel),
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
  requiredLevel: clampUpgradeRequiredLevel(requiredLevel),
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
  requiredLevel: clampUpgradeRequiredLevel(requiredLevel),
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
  requiredLevel: clampUpgradeRequiredLevel(requiredLevel),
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
  requiredLevel: clampUpgradeRequiredLevel(requiredLevel),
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
  requiredLevel: clampUpgradeRequiredLevel(requiredLevel),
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

function createNumericAchievementTiers(rows) {
  return rows.map(([target, rewardVB], index) => ({
    tierIndex: index + 1,
    target: Number(target),
    rewardVB: Number(rewardVB)
  }));
}

const PRESTIGE_ACHIEVEMENT_TIERS = [
  ["Ascendant I", 10],
  ["Ascendant II", 50],
  ["Ascendant III", 150],
  ["Ascendant IV", 500],
  ["Omega I", 1200],
  ["Omega II", 1700],
  ["Omega III", 3400],
  ["Omega IV", 5000],
  ["Nova I", 6000],
  ["Nova II", 7800],
  ["Nova III", 10000],
  ["Nova IV", 14000],
  ["Celestial I", 20000],
  ["Celestial II", 25000],
  ["Celestial III", 30000],
  ["The Last Ascension", 100000]
].map(([milestoneName, rewardVB], index) => ({
  tierIndex: index + 1,
  target: index + 1,
  milestoneName: normalizePrestigeName(milestoneName),
  rewardVB: Number(rewardVB)
}));

export const ACHIEVEMENT_CATALOG = [
  {
    id: "chests_bought_total",
    name: "Chests Bought Total",
    progressType: "numeric",
    metricLabel: "Chests Bought",
    tiers: createNumericAchievementTiers([
      [1, 5],
      [5, 10],
      [15, 15],
      [35, 25],
      [75, 50],
      [150, 100],
      [350, 250],
      [675, 500],
      [1250, 800],
      [2500, 2100],
      [7500, 7000],
      [15000, 13700],
      [35000, 30000]
    ])
  },
  {
    id: "total_clicks",
    name: "Total Clicks",
    progressType: "numeric",
    metricLabel: "Clicks",
    tiers: createNumericAchievementTiers([
      [100, 10],
      [500, 25],
      [1000, 50],
      [2500, 100],
      [5000, 150],
      [10000, 250],
      [15000, 350],
      [25000, 500],
      [50000, 1000],
      [75000, 1750],
      [100000, 3500],
      [150000, 7500],
      [200000, 10000]
    ])
  },
  {
    id: "total_upgrades_bought",
    name: "Total Upgrades Bought",
    progressType: "numeric",
    metricLabel: "Upgrades Bought",
    tiers: createNumericAchievementTiers([
      [1, 25],
      [3, 75],
      [5, 200],
      [10, 600],
      [15, 1400],
      [20, 2800],
      [27, 4800],
      [35, 7100],
      [42, 9200],
      [49, 14600],
      [56, 20000],
      [63, 25000],
      [70, 35000]
    ])
  },
  {
    id: "casino_games_won",
    name: "Casino Games Won",
    progressType: "numeric",
    metricLabel: "Casino Wins",
    tiers: createNumericAchievementTiers([
      [1, 50],
      [5, 200],
      [10, 500],
      [25, 1500],
      [50, 4000],
      [100, 10000],
      [200, 25000],
      [350, 50000],
      [500, 75000],
      [750, 130000],
      [1000, 180000],
      [1500, 300000],
      [2500, 500000]
    ])
  },
  {
    id: "total_vb_earned",
    name: "Total VB Earned",
    progressType: "numeric",
    metricLabel: "Lifetime VB Earned",
    tiers: createNumericAchievementTiers([
      [100, 100],
      [250, 250],
      [500, 500],
      [1000, 1000],
      [2000, 2500],
      [5000, 5000],
      [10000, 10000],
      [20000, 25000],
      [40000, 50000],
      [100000, 100000],
      [250000, 250000],
      [500000, 500000],
      [1000000, 1000000]
    ])
  },
  {
    id: "level_achieved",
    name: "Level Achieved",
    progressType: "numeric",
    metricLabel: "Level",
    tiers: createNumericAchievementTiers([
      [2, 100],
      [5, 200],
      [7, 500],
      [9, 1200],
      [10, 1400],
      [13, 2500],
      [15, 3500],
      [17, 5000],
      [20, 7500],
      [25, 12500],
      [30, 20000],
      [35, 28000],
      [40, 40000]
    ])
  },
  {
    id: "total_mythics_earned",
    name: "Total Mythics Earned",
    progressType: "numeric",
    metricLabel: "Mythic Drops",
    tiers: createNumericAchievementTiers([
      [1, 500],
      [2, 1500],
      [4, 2500],
      [6, 5000],
      [10, 15000],
      [14, 25000],
      [18, 40000],
      [23, 60000],
      [27, 85000],
      [31, 115000],
      [34, 150000],
      [37, 200000],
      [40, 250000]
    ])
  },
  {
    id: "prestige_achieved",
    name: "Prestige Achieved",
    progressType: "prestige",
    metricLabel: "Milestones",
    tiers: PRESTIGE_ACHIEVEMENT_TIERS
  },
  {
    id: "weapons_earned_total",
    name: "Weapons Earned Total",
    progressType: "numeric",
    metricLabel: "Weapons Earned",
    tiers: createNumericAchievementTiers([
      [1, 10],
      [5, 25],
      [20, 40],
      [40, 75],
      [75, 150],
      [150, 400],
      [500, 1000],
      [1500, 3500],
      [5000, 6000],
      [12500, 14500],
      [20000, 24300],
      [35000, 38000],
      [60000, 75000]
    ])
  },
  {
    id: "total_weapons_sold",
    name: "Total Weapons Sold",
    progressType: "numeric",
    metricLabel: "Weapons Sold",
    tiers: createNumericAchievementTiers([
      [1, 10],
      [5, 25],
      [20, 40],
      [40, 75],
      [75, 150],
      [150, 400],
      [500, 1000],
      [1500, 3000],
      [5000, 5000],
      [12500, 13000],
      [20000, 21000],
      [35000, 33000],
      [60000, 65000]
    ])
  },
  {
    id: "total_vbucks_betted_in_casino",
    name: "Total V-Bucks Betted In Casino",
    progressType: "numeric",
    metricLabel: "Casino Wagered (1 chip = 1 VB)",
    tiers: createNumericAchievementTiers([
      [100, 50],
      [500, 250],
      [1000, 500],
      [2500, 1250],
      [5000, 2500],
      [10000, 5000],
      [20000, 10000],
      [40000, 20000],
      [100000, 50000],
      [500000, 250000],
      [1000000, 500000],
      [1500000, 750000],
      [2500000, 1250000]
    ])
  }
];

export const ACHIEVEMENT_CATEGORY_IDS = ACHIEVEMENT_CATALOG.map((entry) => entry.id);
export const ACHIEVEMENT_BY_ID = ACHIEVEMENT_CATALOG.reduce((acc, entry) => {
  acc[entry.id] = entry;
  return acc;
}, {});

export const ACHIEVEMENTS = ACHIEVEMENT_CATALOG;


```

## src/state.js

```js
import { MAX_LEVEL, VERSION } from "./config.js";
import {
  BASE_VB_PER_CLICK,
  CASINO_CONFIG,
  CASINO_STATS_DEFAULTS,
  CHEST_IDS,
  LEVEL_PROGRESSION_TABLE,
  META_DEFAULTS,
  PRESTIGE_MILESTONE_TO_CHEST_ID,
  RARITY_ORDER,
  SETTINGS_DEFAULTS,
  STATS_DEFAULTS,
  createChestCooldownDefaults,
  createOwnedChestsDefaults,
  createUpgradeOwnedDefaults,
  createUpgradeTotalsDefaults,
  getLegacyLevelThresholdV1
} from "./data.js";
import {
  INVENTORY_PAGE_SIZE,
  clampPageNumber,
  normalizeInventorySort,
  sanitizeSelectedMap
} from "./inventory.js";
import { ensureAchievementsForState } from "./achievements.js";
import { applyDerivedUpgrades } from "./upgrades.js";
import { normalizeXpState } from "./xp.js";
import { emit } from "./events.js";
import { clamp, createUid, roundXp, safeNumber } from "./utils.js";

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
  const iconPath = String(item?.iconPath ?? item?.icon ?? "/assets/ui/vbuck-img-2.o.png");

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
      migratedXpThresholds_v2: META_DEFAULTS.migratedXpThresholds_v2,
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
      total: 0,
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
      totalChestsBought: STATS_DEFAULTS.totalChestsBought,
      totalUpgradesBought: STATS_DEFAULTS.totalUpgradesBought,
      casinoGamesWon: STATS_DEFAULTS.casinoGamesWon,
      totalVBEarnedLifetime: STATS_DEFAULTS.totalVBEarnedLifetime,
      totalWeaponsEarned: STATS_DEFAULTS.totalWeaponsEarned,
      totalWeaponsSold: STATS_DEFAULTS.totalWeaponsSold,
      totalMythicsEarned: STATS_DEFAULTS.totalMythicsEarned,
      totalCasinoWagered: STATS_DEFAULTS.totalCasinoWagered,
      totalVBFromAchievementRewards: STATS_DEFAULTS.totalVBFromAchievementRewards,
      totalChestsOpened: 0,
      totalDrops: STATS_DEFAULTS.totalDrops,
      totalVBSpent: 0,
      totalChipsWagered: 0,
      totalOfflineVB: STATS_DEFAULTS.totalOfflineVB,
      totalVBEarnedFromLevelRewards: STATS_DEFAULTS.totalVBEarnedFromLevelRewards,
      totalVBEarnedFromSales: STATS_DEFAULTS.totalVBEarnedFromSales,
      totalChipsFromConversions: STATS_DEFAULTS.totalChipsFromConversions,
      totalVBConvertedToChips: STATS_DEFAULTS.totalVBConvertedToChips,
      totalChipsFromVBConversion: STATS_DEFAULTS.totalChipsFromVBConversion,
      totalConversionsVBToChipsCount: STATS_DEFAULTS.totalConversionsVBToChipsCount,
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
      count: 1,
      points: 1,
      xpMultiplier: 1.1,
      unlockedMilestones: {
        "Ascendant I": true
      },
      unlockedChestTiers: {
        [PRESTIGE_MILESTONE_TO_CHEST_ID["Ascendant I"]]: true
      },
      lastMilestoneName: "Ascendant I"
    }
  };
}

let gameState = createDefaultState();

function emitStateUpdated(source = "state") {
  emit("state:updated", {
    source,
    state: gameState,
    ts: Date.now()
  });
}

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
  state.meta.migratedXpThresholds_v2 = Boolean(
    state.meta.migratedXpThresholds_v2 ?? META_DEFAULTS.migratedXpThresholds_v2
  );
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

  const fallbackLegacyLevel = clamp(Math.floor(safeNumber(state.xp.level, 1)), 1, MAX_LEVEL);
  const fallbackLegacyProgress = Math.max(0, roundXp(safeNumber(state.xp.xp, 0)));
  const fallbackTotal = Math.max(
    0,
    roundXp(getLegacyLevelThresholdV1(fallbackLegacyLevel) + fallbackLegacyProgress)
  );
  state.xp.total = Math.max(0, roundXp(safeNumber(state.xp.total, fallbackTotal)));
  state.xp.level = clamp(Math.floor(safeNumber(state.xp.level, fallbackLegacyLevel)), 1, MAX_LEVEL);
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
  state.stats.totalChestsBought = Math.max(0, Math.floor(safeNumber(
    state.stats.totalChestsBought,
    STATS_DEFAULTS.totalChestsBought
  )));
  state.stats.totalUpgradesBought = Math.max(0, Math.floor(safeNumber(
    state.stats.totalUpgradesBought,
    STATS_DEFAULTS.totalUpgradesBought
  )));
  state.stats.casinoGamesWon = Math.max(0, Math.floor(safeNumber(
    state.stats.casinoGamesWon,
    STATS_DEFAULTS.casinoGamesWon
  )));
  state.stats.totalVBEarnedLifetime = Math.max(0, safeNumber(
    state.stats.totalVBEarnedLifetime,
    STATS_DEFAULTS.totalVBEarnedLifetime
  ));
  state.stats.totalWeaponsEarned = Math.max(0, Math.floor(safeNumber(
    state.stats.totalWeaponsEarned,
    STATS_DEFAULTS.totalWeaponsEarned
  )));
  state.stats.totalWeaponsSold = Math.max(0, Math.floor(safeNumber(
    state.stats.totalWeaponsSold,
    STATS_DEFAULTS.totalWeaponsSold
  )));
  state.stats.totalMythicsEarned = Math.max(0, Math.floor(safeNumber(
    state.stats.totalMythicsEarned,
    STATS_DEFAULTS.totalMythicsEarned
  )));
  state.stats.totalCasinoWagered = Math.max(0, safeNumber(
    state.stats.totalCasinoWagered,
    STATS_DEFAULTS.totalCasinoWagered
  ));
  state.stats.totalVBFromAchievementRewards = Math.max(0, safeNumber(
    state.stats.totalVBFromAchievementRewards,
    STATS_DEFAULTS.totalVBFromAchievementRewards
  ));
  if (state.stats.totalVBEarnedLifetime <= 0) {
    const approxLifetime = Math.max(
      0,
      safeNumber(state.currencies.vb, 0)
      + safeNumber(state.stats.totalVBSpent, 0)
      + safeNumber(state.stats.totalVBConvertedToChips, 0)
    );
    state.stats.totalVBEarnedLifetime = approxLifetime;
  }
  state.stats.totalChestsOpened = Math.max(0, Math.floor(safeNumber(state.stats.totalChestsOpened, 0)));
  state.stats.totalDrops = Math.max(0, Math.floor(safeNumber(state.stats.totalDrops, STATS_DEFAULTS.totalDrops)));
  state.stats.totalVBSpent = Math.max(0, safeNumber(state.stats.totalVBSpent, 0));
  state.stats.totalChipsWagered = Math.max(0, safeNumber(state.stats.totalChipsWagered, 0));
  state.stats.totalOfflineVB = Math.max(0, safeNumber(state.stats.totalOfflineVB, STATS_DEFAULTS.totalOfflineVB));
  state.stats.totalVBEarnedFromLevelRewards = Math.max(0, safeNumber(
    state.stats.totalVBEarnedFromLevelRewards,
    STATS_DEFAULTS.totalVBEarnedFromLevelRewards
  ));
  state.stats.totalVBEarnedFromSales = Math.max(0, safeNumber(
    state.stats.totalVBEarnedFromSales,
    STATS_DEFAULTS.totalVBEarnedFromSales
  ));
  state.stats.totalChipsFromConversions = Math.max(0, safeNumber(
    state.stats.totalChipsFromConversions,
    STATS_DEFAULTS.totalChipsFromConversions
  ));
  state.stats.totalVBConvertedToChips = Math.max(0, safeNumber(
    state.stats.totalVBConvertedToChips,
    STATS_DEFAULTS.totalVBConvertedToChips
  ));
  state.stats.totalChipsFromVBConversion = Math.max(0, safeNumber(
    state.stats.totalChipsFromVBConversion,
    STATS_DEFAULTS.totalChipsFromVBConversion
  ));
  state.stats.totalConversionsVBToChipsCount = Math.max(0, Math.floor(safeNumber(
    state.stats.totalConversionsVBToChipsCount,
    STATS_DEFAULTS.totalConversionsVBToChipsCount
  )));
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

  if (!state.prestige || typeof state.prestige !== "object" || Array.isArray(state.prestige)) {
    state.prestige = {};
  }
  state.prestige.count = Math.max(0, Math.floor(safeNumber(state.prestige.count, 0)));
  state.prestige.points = Math.max(0, Math.floor(safeNumber(state.prestige.points, 0)));
  state.prestige.xpMultiplier = Math.max(1, safeNumber(state.prestige.xpMultiplier, 1));
  state.prestige.lastMilestoneName = state.prestige.lastMilestoneName
    ? String(state.prestige.lastMilestoneName)
    : null;
  if (!state.prestige.unlockedMilestones || typeof state.prestige.unlockedMilestones !== "object" || Array.isArray(state.prestige.unlockedMilestones)) {
    state.prestige.unlockedMilestones = {};
  }
  if (!state.prestige.unlockedChestTiers || typeof state.prestige.unlockedChestTiers !== "object" || Array.isArray(state.prestige.unlockedChestTiers)) {
    state.prestige.unlockedChestTiers = {};
  }
  for (const milestone of LEVEL_PROGRESSION_TABLE) {
    if (!milestone.prestigeName) {
      continue;
    }
    const key = String(milestone.prestigeName);
    state.prestige.unlockedMilestones[key] = Boolean(state.prestige.unlockedMilestones[key]);
  }
  if (state.prestige.lastMilestoneName) {
    state.prestige.unlockedMilestones[state.prestige.lastMilestoneName] = true;
  }
  const baselineMilestoneName = "Ascendant I";
  if (
    !state.prestige.unlockedMilestones[baselineMilestoneName]
    && state.xp.level >= 1
    && state.prestige.count === 0
    && state.prestige.points === 0
    && state.prestige.xpMultiplier <= 1.000001
  ) {
    state.prestige.unlockedMilestones[baselineMilestoneName] = true;
    state.prestige.lastMilestoneName = baselineMilestoneName;
    state.prestige.count = 1;
    state.prestige.points = 1;
    state.prestige.xpMultiplier = 1.1;
  }
  const baselineChestId = PRESTIGE_MILESTONE_TO_CHEST_ID[baselineMilestoneName];
  if (state.prestige.unlockedMilestones[baselineMilestoneName] && baselineChestId) {
    state.prestige.unlockedChestTiers[baselineChestId] = true;
  }

  recomputeDerivedTotals(state);
  if (!state.meta.migratedXpThresholds_v2) {
    state.meta.migratedXpThresholds_v2 = true;
  }
}

export function setState(nextState) {
  gameState = nextState;
  sanitizeState(gameState);
  emitStateUpdated("setState");
  return gameState;
}

export function updateState(mutator, source = "updateState") {
  mutator(gameState);
  sanitizeState(gameState);
  emitStateUpdated(source);
  return gameState;
}

export const mutateState = updateState;

export function mergeState(patch, source = "mergeState") {
  gameState = deepMerge(gameState, patch);
  sanitizeState(gameState);
  emitStateUpdated(source);
  return gameState;
}

export function patchState(path, value, source = "patchState") {
  setByPath(gameState, path, value);
  sanitizeState(gameState);
  emitStateUpdated(source);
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
  const legacyLevelForTotal = clamp(Math.floor(safeNumber(legacyLevelValue, 1)), 1, MAX_LEVEL);
  const legacyApproxTotal = Math.max(
    0,
    roundXp(getLegacyLevelThresholdV1(legacyLevelForTotal) + Math.max(0, safeNumber(legacyXpValue, 0)))
  );
  const explicitTotal = rawState.xp?.total;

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
      migratedXpThresholds_v2: rawState.meta?.migratedXpThresholds_v2 ?? base.meta.migratedXpThresholds_v2,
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
      total: explicitTotal ?? legacyApproxTotal ?? base.xp.total,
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
      totalChestsBought: rawState.stats?.totalChestsBought ?? base.stats.totalChestsBought,
      totalUpgradesBought: rawState.stats?.totalUpgradesBought ?? base.stats.totalUpgradesBought,
      casinoGamesWon: rawState.stats?.casinoGamesWon ?? base.stats.casinoGamesWon,
      totalVBEarnedLifetime: rawState.stats?.totalVBEarnedLifetime ?? base.stats.totalVBEarnedLifetime,
      totalWeaponsEarned: rawState.stats?.totalWeaponsEarned ?? base.stats.totalWeaponsEarned,
      totalWeaponsSold: rawState.stats?.totalWeaponsSold ?? base.stats.totalWeaponsSold,
      totalMythicsEarned: rawState.stats?.totalMythicsEarned ?? base.stats.totalMythicsEarned,
      totalCasinoWagered: rawState.stats?.totalCasinoWagered ?? base.stats.totalCasinoWagered,
      totalVBFromAchievementRewards: rawState.stats?.totalVBFromAchievementRewards
        ?? base.stats.totalVBFromAchievementRewards,
      totalChestsOpened: rawState.stats?.totalChestsOpened ?? base.stats.totalChestsOpened,
      totalDrops: rawState.stats?.totalDrops ?? base.stats.totalDrops,
      totalVBSpent: rawState.stats?.totalVBSpent ?? base.stats.totalVBSpent,
      totalChipsWagered: rawState.stats?.totalChipsWagered ?? base.stats.totalChipsWagered,
      totalOfflineVB: rawState.stats?.totalOfflineVB ?? base.stats.totalOfflineVB,
      totalVBEarnedFromLevelRewards: rawState.stats?.totalVBEarnedFromLevelRewards
        ?? base.stats.totalVBEarnedFromLevelRewards,
      totalVBEarnedFromSales: rawState.stats?.totalVBEarnedFromSales ?? base.stats.totalVBEarnedFromSales,
      totalChipsFromConversions: rawState.stats?.totalChipsFromConversions ?? base.stats.totalChipsFromConversions,
      totalVBConvertedToChips: rawState.stats?.totalVBConvertedToChips ?? base.stats.totalVBConvertedToChips,
      totalChipsFromVBConversion: rawState.stats?.totalChipsFromVBConversion ?? base.stats.totalChipsFromVBConversion,
      totalConversionsVBToChipsCount: rawState.stats?.totalConversionsVBToChipsCount
        ?? base.stats.totalConversionsVBToChipsCount,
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
      xpMultiplier: rawState.prestige?.xpMultiplier ?? base.prestige.xpMultiplier,
      unlockedMilestones: rawState.prestige?.unlockedMilestones ?? base.prestige.unlockedMilestones,
      unlockedChestTiers: rawState.prestige?.unlockedChestTiers ?? base.prestige.unlockedChestTiers,
      lastMilestoneName: rawState.prestige?.lastMilestoneName ?? base.prestige.lastMilestoneName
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
  return {
    ok: false,
    reason: "Manual prestige reset is disabled. Prestige now unlocks automatically at milestone levels.",
    pointsGained: 0,
    ts: Math.max(0, Math.floor(safeNumber(nowMs, Date.now())))
  };
}




```

## src/xp.js

```js
import { MAX_LEVEL } from "./config.js";
import {
  LEVEL_PROGRESSION_TABLE,
  PRESTIGE_MILESTONE_TO_CHEST_ID,
  getLevelEntry,
  getLegacyLevelThresholdV1,
  getLevelThresholdToReach
} from "./data.js";
import { clamp, roundXp, safeNumber } from "./utils.js";

const XP_LEVEL_UP_SAFETY_CAP = 1000;

function getXpSourceStatKey(source) {
  const key = String(source ?? "other").toLowerCase();
  if (key === "click") {
    return "totalXPFromClicks";
  }
  if (key === "chest") {
    return "totalXPFromChests";
  }
  if (key === "casino") {
    return "totalXPFromCasino";
  }
  return "";
}

function ensurePrestigeShape(state) {
  if (!state.prestige || typeof state.prestige !== "object" || Array.isArray(state.prestige)) {
    state.prestige = {};
  }

  state.prestige.count = Math.max(0, Math.floor(safeNumber(state.prestige.count, 0)));
  state.prestige.points = Math.max(0, Math.floor(safeNumber(state.prestige.points, 0)));
  state.prestige.xpMultiplier = Math.max(1, safeNumber(state.prestige.xpMultiplier, 1));
  state.prestige.lastMilestoneName = state.prestige.lastMilestoneName
    ? String(state.prestige.lastMilestoneName)
    : null;

  if (!state.prestige.unlockedMilestones || typeof state.prestige.unlockedMilestones !== "object" || Array.isArray(state.prestige.unlockedMilestones)) {
    state.prestige.unlockedMilestones = {};
  }
  if (!state.prestige.unlockedChestTiers || typeof state.prestige.unlockedChestTiers !== "object" || Array.isArray(state.prestige.unlockedChestTiers)) {
    state.prestige.unlockedChestTiers = {};
  }

  if (state.prestige.lastMilestoneName) {
    state.prestige.unlockedMilestones[state.prestige.lastMilestoneName] = true;
    const chestId = PRESTIGE_MILESTONE_TO_CHEST_ID[state.prestige.lastMilestoneName];
    if (chestId) {
      state.prestige.unlockedChestTiers[chestId] = true;
    }
  }
}

function ensureXpAndStatsShape(state) {
  if (!state.xp || typeof state.xp !== "object" || Array.isArray(state.xp)) {
    state.xp = {};
  }
  if (!state.stats || typeof state.stats !== "object" || Array.isArray(state.stats)) {
    state.stats = {};
  }
  if (!state.currencies || typeof state.currencies !== "object" || Array.isArray(state.currencies)) {
    state.currencies = { vb: 0, chips: 0 };
  }

  ensurePrestigeShape(state);

  const fallbackLevel = clamp(Math.floor(safeNumber(state.xp.level, 1)), 1, MAX_LEVEL);
  const legacyProgressXp = Math.max(0, roundXp(safeNumber(state.xp.xp, 0)));
  const fallbackTotal = roundXp(getLegacyLevelThresholdV1(fallbackLevel) + legacyProgressXp);

  state.xp.total = Math.max(0, roundXp(safeNumber(state.xp.total, fallbackTotal)));
  state.xp.level = fallbackLevel;
  state.xp.totalXpEarned = Math.max(0, roundXp(safeNumber(state.xp.totalXpEarned, 0)));

  state.stats.totalXPFromClicks = Math.max(0, roundXp(safeNumber(state.stats.totalXPFromClicks, 0)));
  state.stats.totalXPFromChests = Math.max(0, roundXp(safeNumber(state.stats.totalXPFromChests, 0)));
  state.stats.totalXPFromCasino = Math.max(0, roundXp(safeNumber(state.stats.totalXPFromCasino, 0)));
  state.stats.totalVBEarnedFromLevelRewards = Math.max(0, roundXp(safeNumber(state.stats.totalVBEarnedFromLevelRewards, 0)));

  state.currencies.vb = Math.max(0, safeNumber(state.currencies.vb, 0));
}

export function getTotalXpMultiplier(state) {
  const upgradeXpMult = Math.max(0, safeNumber(state?.upgrades?.totals?.xpMult, 1));
  const prestigeXpMult = Math.max(1, safeNumber(state?.prestige?.xpMultiplier, 1));
  const achievementXpMult = Math.max(0, safeNumber(state?.achievements?.bonuses?.xpMult, 1));
  return Math.max(0, roundXp(upgradeXpMult * prestigeXpMult * achievementXpMult));
}

export function computeLevelFromTotalXp(totalXp) {
  const total = Math.max(0, safeNumber(totalXp, 0));
  let level = 1;

  for (let candidate = 2; candidate <= MAX_LEVEL; candidate += 1) {
    const threshold = getLevelThresholdToReach(candidate);
    if (total >= threshold) {
      level = candidate;
    } else {
      break;
    }
  }

  return level;
}

function applyPrestigeMilestone(state, entry, nowMs) {
  const milestoneName = String(entry?.prestigeName ?? "").trim();
  if (!milestoneName) {
    return null;
  }
  if (state.prestige.unlockedMilestones[milestoneName]) {
    return null;
  }

  const pointsGained = 1;
  state.prestige.unlockedMilestones[milestoneName] = true;
  state.prestige.lastMilestoneName = milestoneName;
  state.prestige.count += 1;
  state.prestige.points += pointsGained;
  state.prestige.xpMultiplier = Math.max(
    1,
    Number((safeNumber(state.prestige.xpMultiplier, 1) * 1.1).toFixed(6))
  );

  const unlockedChestId = PRESTIGE_MILESTONE_TO_CHEST_ID[milestoneName] ?? null;
  if (unlockedChestId) {
    state.prestige.unlockedChestTiers[unlockedChestId] = true;
  }

  return {
    name: milestoneName,
    level: entry.level,
    pointsGained,
    unlockedChestId,
    prestigeCount: state.prestige.count,
    xpMultiplier: state.prestige.xpMultiplier,
    ts: nowMs
  };
}

export function normalizeXpState(state) {
  ensureXpAndStatsShape(state);
  const oldLevel = clamp(Math.floor(safeNumber(state.xp.level, 1)), 1, MAX_LEVEL);
  state.xp.total = Math.max(0, roundXp(safeNumber(state.xp.total, 0)));
  const recomputedLevel = computeLevelFromTotalXp(state.xp.total);
  state.xp.level = clamp(recomputedLevel, 1, MAX_LEVEL);

  return {
    oldLevel,
    newLevel: state.xp.level,
    levelChanged: oldLevel !== state.xp.level
  };
}

export function addXpInState(state, baseAmount, source = "other", nowMs = Date.now()) {
  ensureXpAndStatsShape(state);

  const base = Math.max(0, roundXp(safeNumber(baseAmount, 0)));
  if (base <= 0) {
    return {
      ok: false,
      source,
      baseAmount: 0,
      awardedXP: 0,
      totalMultiplier: getTotalXpMultiplier(state),
      levelUps: 0,
      levelUpEvents: [],
      milestoneEvents: [],
      hitSafetyCap: false,
      reason: "non-positive-base-xp"
    };
  }

  const totalMultiplier = getTotalXpMultiplier(state);
  const awardedXP = Math.max(0, roundXp(base * totalMultiplier));
  if (awardedXP <= 0) {
    return {
      ok: false,
      source,
      baseAmount: base,
      awardedXP: 0,
      totalMultiplier,
      levelUps: 0,
      levelUpEvents: [],
      milestoneEvents: [],
      hitSafetyCap: false,
      reason: "zero-award-after-multiplier"
    };
  }

  state.xp.total = roundXp(state.xp.total + awardedXP);
  state.xp.totalXpEarned = roundXp(state.xp.totalXpEarned + awardedXP);

  const sourceStatKey = getXpSourceStatKey(source);
  if (sourceStatKey) {
    state.stats[sourceStatKey] = roundXp(safeNumber(state.stats[sourceStatKey], 0) + awardedXP);
  }

  const oldLevel = clamp(Math.floor(safeNumber(state.xp.level, 1)), 1, MAX_LEVEL);
  const computedNewLevel = computeLevelFromTotalXp(state.xp.total);
  const targetLevel = clamp(computedNewLevel, oldLevel, MAX_LEVEL);

  const levelUpEvents = [];
  const milestoneEvents = [];
  let hitSafetyCap = false;
  let processedLevels = 0;

  for (let level = oldLevel + 1; level <= targetLevel; level += 1) {
    processedLevels += 1;
    if (processedLevels > XP_LEVEL_UP_SAFETY_CAP) {
      hitSafetyCap = true;
      break;
    }

    const entry = getLevelEntry(level);
    const rewardVB = Math.max(0, safeNumber(entry.cashRewardVB, 0));
    if (rewardVB > 0) {
      state.currencies.vb += rewardVB;
      state.stats.totalVBEarnedLifetime = roundXp(
        safeNumber(state.stats.totalVBEarnedLifetime, 0) + rewardVB
      );
      state.stats.totalVBEarnedFromLevelRewards = roundXp(
        safeNumber(state.stats.totalVBEarnedFromLevelRewards, 0) + rewardVB
      );
    }

    const milestone = applyPrestigeMilestone(state, entry, nowMs);
    if (milestone) {
      milestoneEvents.push(milestone);
    }

    levelUpEvents.push({
      level,
      rewardVB,
      prestigeName: milestone?.name ?? null,
      milestone,
      ts: nowMs
    });
  }

  const lastProcessedLevel = levelUpEvents.length > 0
    ? levelUpEvents[levelUpEvents.length - 1].level
    : oldLevel;
  state.xp.level = clamp(lastProcessedLevel, 1, MAX_LEVEL);

  return {
    ok: true,
    source,
    baseAmount: base,
    awardedXP,
    totalMultiplier,
    oldLevel,
    newLevel: state.xp.level,
    levelUps: Math.max(0, state.xp.level - oldLevel),
    levelUpEvents,
    milestoneEvents,
    hitSafetyCap
  };
}

export function getXpProgressFromState(state) {
  ensureXpAndStatsShape(state);

  const totalXp = Math.max(0, roundXp(safeNumber(state.xp.total, 0)));
  const level = computeLevelFromTotalXp(totalXp);
  const atMaxLevel = level >= MAX_LEVEL;

  const levelThreshold = getLevelThresholdToReach(level);
  const nextThreshold = atMaxLevel
    ? Math.max(levelThreshold, safeNumber(getLevelEntry(MAX_LEVEL)?.xpCap, levelThreshold))
    : getLevelThresholdToReach(level + 1);

  const inLevel = atMaxLevel
    ? Math.max(0, roundXp(totalXp - levelThreshold))
    : Math.max(0, roundXp(totalXp - levelThreshold));
  const toNext = atMaxLevel
    ? Math.max(0, roundXp(nextThreshold - levelThreshold))
    : Math.max(1, roundXp(nextThreshold - levelThreshold));
  const ratio = atMaxLevel ? 1 : clamp(inLevel / toNext, 0, 1);

  return {
    level,
    totalXp,
    currentXp: inLevel,
    levelThreshold,
    nextThreshold,
    toNext,
    ratio,
    atMaxLevel,
    upgradeXpMult: Math.max(0, safeNumber(state?.upgrades?.totals?.xpMult, 1)),
    prestigeXpMult: Math.max(1, safeNumber(state?.prestige?.xpMultiplier, 1)),
    achievementXpMult: Math.max(0, safeNumber(state?.achievements?.bonuses?.xpMult, 1)),
    totalXpMult: getTotalXpMultiplier(state)
  };
}

export function canPrestige(state) {
  const level = Math.max(1, Math.floor(safeNumber(state?.xp?.level, 1)));
  return level >= MAX_LEVEL;
}

export function computePrestigePointsForLevel(level) {
  const safeLevel = Math.max(1, Math.floor(safeNumber(level, 1)));
  return safeLevel >= 1 ? 1 : 0;
}

export function getPrestigePreview(state) {
  ensureXpAndStatsShape(state);
  const level = computeLevelFromTotalXp(state.xp.total);
  const reachedMilestones = LEVEL_PROGRESSION_TABLE
    .filter((entry) => entry.prestigeName && entry.level <= level);
  const currentMilestoneName = reachedMilestones.length > 0
    ? String(reachedMilestones[reachedMilestones.length - 1].prestigeName)
    : "None";
  const nextMilestone = LEVEL_PROGRESSION_TABLE.find((entry) => {
    if (!entry.prestigeName) {
      return false;
    }
    return entry.level > level;
  }) ?? null;

  return {
    unlocked: false,
    level,
    unlockLevel: MAX_LEVEL,
    pointsGained: 1,
    currentXpMultiplier: Math.max(1, safeNumber(state.prestige.xpMultiplier, 1)),
    nextXpMultiplier: Number((Math.max(1, safeNumber(state.prestige.xpMultiplier, 1)) * 1.1).toFixed(6)),
    prestigeCount: Math.max(0, Math.floor(safeNumber(state.prestige.count, 0))),
    prestigePoints: Math.max(0, Math.floor(safeNumber(state.prestige.points, 0))),
    currentMilestoneName,
    nextMilestoneLevel: nextMilestone?.level ?? null,
    nextMilestoneName: nextMilestone?.prestigeName ?? null
  };
}

```

## src/ui.js

```js

import { subscribe } from "./events.js";
import { MAX_LEVEL } from "./config.js";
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
  getAchievementCategoryStatus,
  getAchievementCatalog,
  getAchievementTierStatuses,
  getClaimableAchievementCount
} from "./achievements.js";
import {
  formatUpgradeEffectText,
  getUpgradeOrderLockInfo,
  getOwnedUpgradeLevel,
  getUpgradeCatalog,
  getUpgradeFailureReason
} from "./upgrades.js";
import {
  computeChestPricingDetails,
  createDiscountMathDetails,
  getChestCooldownRemainingMs,
  getChestCooldownRemainingSeconds,
  getChestUnlockRequirement,
  getOwnedChestCount,
  isChestUnlocked
} from "./shop.js";
import {
  clamp,
  formatClockTime,
  formatDurationHHMMSS,
  formatNumber,
  round2,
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
  achievementRenderKey: "",
  openingChests: new Set(),
  activeReveal: null,
  inventorySearchQuery: "",
  lastInventoryBulkSummary: "No bulk action yet.",
  lastVisibleInventoryUids: [],
  casinoActiveGame: "coinflip",
  coinflipChoice: "heads",
  slotFinalReels: ["?", "?", "?"],
  slotsSpinTimer: null,
  jackpotSpinTimer: null,
  casinoVBToChipsModalOpen: false,
  lastRenderedState: null,
  coreHandlersBound: false,
  eventSubscriptionsBound: false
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
  refs.headerPrestigeName = document.getElementById("header-prestige-name");
  refs.headerPrestigePoints = document.getElementById("header-prestige-points");
  refs.headerPrestigeXpMult = document.getElementById("header-prestige-xp-mult");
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
  refs.earnVbuckClick = document.getElementById("earn-vbuck-click");
  refs.earnClickContainer = refs.earnVbuckClick?.closest(".earn-click-container") ?? null;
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
  refs.casinoExchangeVbBalance = document.getElementById("casino-exchange-vb-balance");
  refs.casinoExchangeChipsBalance = document.getElementById("casino-exchange-chips-balance");
  refs.casinoVBConvertInput = document.getElementById("casino-vb-convert-input");
  refs.casinoVBConvertBtn = document.getElementById("casino-vb-convert-btn");
  refs.casinoVBMaxBtn = document.getElementById("casino-vb-max-btn");
  refs.casinoVBHalfBtn = document.getElementById("casino-vb-half-btn");
  refs.casinoVBConvertPreview = document.getElementById("casino-vb-convert-preview");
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

function resolveAssetPath(pathValue) {
  const raw = String(pathValue ?? "").trim();
  if (!raw) {
    return "";
  }

  if (window.location.protocol === "file:" && raw.startsWith("/")) {
    return raw.slice(1);
  }

  return raw;
}

function setImageSourceWithFallback(element, sourcePath, fallbackPath) {
  if (!element) {
    return;
  }

  const safeFallback = resolveAssetPath(fallbackPath ?? "assets/ui/vbuck-img-2.o.png");
  element.onerror = () => {
    if (element.dataset.fallbackApplied === "1") {
      return;
    }
    element.dataset.fallbackApplied = "1";
    element.src = safeFallback;
  };
  element.dataset.fallbackApplied = "0";
  element.src = resolveAssetPath(sourcePath ?? safeFallback);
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

function populateAutoOpenChestOptions() {
  if (!refs.settingAutoOpenChestId) {
    return;
  }

  refs.settingAutoOpenChestId.innerHTML = "";
  for (const chest of CHEST_CATALOG) {
    const option = document.createElement("option");
    option.value = chest.id;
    option.textContent = chest.family === "prestige"
      ? `${chest.name} (Prestige)`
      : chest.name;
    refs.settingAutoOpenChestId.appendChild(option);
  }
}

function pushToast(message, type = "info") {
  const node = document.createElement("div");
  node.className = `toast ${type}`;
  node.textContent = message;
  refs.toastContainer.appendChild(node);
  setTimeout(() => node.remove(), 3200);
}

function spawnEarnClickFeedback(amount, animationsEnabled = true) {
  if (!refs.earnVbuckClick || !refs.earnClickContainer) {
    return;
  }

  const floating = document.createElement("span");
  floating.className = "click-floating-text";
  floating.textContent = `+${formatNumber(amount)} VB`;
  floating.style.left = `${45 + ((Math.random() * 20) - 10)}%`;
  refs.earnClickContainer.appendChild(floating);
  setTimeout(() => floating.remove(), animationsEnabled ? 760 : 220);

  refs.earnVbuckClick.classList.remove("click-feedback-pulse");
  void refs.earnVbuckClick.offsetWidth;
  refs.earnVbuckClick.classList.add("click-feedback-pulse");
  setTimeout(() => refs.earnVbuckClick?.classList.remove("click-feedback-pulse"), 180);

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
    refs.earnClickContainer.appendChild(particle);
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
  runtime.casinoVBToChipsModalOpen = config?.context === "vb-to-chips";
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
  runtime.casinoVBToChipsModalOpen = false;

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
        <div class="shop-grid-groups">
          <section class="shop-grid-section">
            <h3>Core Chests</h3>
            <div id="shop-core-chest-grid" class="shop-chest-grid"></div>
          </section>
          <section class="shop-grid-section">
            <h3>Prestige Chests</h3>
            <div id="shop-prestige-chest-grid" class="shop-chest-grid"></div>
          </section>
        </div>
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

  refs.shopCoreChestGrid = refs.shopItems.querySelector("#shop-core-chest-grid");
  refs.shopPrestigeChestGrid = refs.shopItems.querySelector("#shop-prestige-chest-grid");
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

    const lockOverlay = document.createElement("div");
    lockOverlay.className = "shop-lock-overlay hidden";

    const lockTitle = document.createElement("strong");
    lockTitle.textContent = "Locked";
    const lockRequirement = document.createElement("span");
    lockRequirement.className = "shop-lock-requirement";
    lockOverlay.append(lockTitle, lockRequirement);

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
      <span><img src="/assets/ui/vbuck-img-2.o.png" alt="VB"> <strong class="shop-base-price">0</strong></span>
    `;

    const finalRow = document.createElement("div");
    finalRow.className = "shop-price-row";
    finalRow.innerHTML = `
      <span>Price</span>
      <span><img src="/assets/ui/vbuck-img-2.o.png" alt="VB"> <strong class="shop-final-price">0</strong></span>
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

    card.append(overlay, lockOverlay, image, title, description, rarity, rates, baseRow, finalRow, ownedRow, reason, buyButton);
    const targetGrid = chest.family === "prestige" ? refs.shopPrestigeChestGrid : refs.shopCoreChestGrid;
    targetGrid.appendChild(card);

    runtime.chestDom.set(chest.id, {
      overlay,
      overlayBar,
      overlayText,
      lockOverlay,
      lockRequirement,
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

  const requiredLevelLabel = upgrade.requiredLevel >= MAX_LEVEL
    ? `${MAX_LEVEL} (MAX)`
    : formatNumber(upgrade.requiredLevel);

  return [
    upgrade.name,
    `Category: ${getUpgradeCategoryLabel(upgrade.category)}`,
    `Effect: ${formatUpgradeEffectText(upgrade)}`,
    `Level: ${ownedLevel}/${upgrade.maxLevel}`,
    `Cost: ${formatNumber(upgrade.costVB)} VB`,
    `Required level: ${requiredLevelLabel}`,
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
    setImageSourceWithFallback(icon, upgrade.iconPath ?? "/assets/ui/vbuck-img-2.o.png", "/assets/ui/vbuck-img-2.o.png");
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
    requiredText.textContent = upgrade.requiredLevel >= MAX_LEVEL
      ? `Requires Level: ${MAX_LEVEL} (MAX)`
      : `Requires Level: ${formatNumber(upgrade.requiredLevel)}`;

    const reason = document.createElement("p");
    reason.className = "upgrade-reason hidden";

    const lockOverlay = document.createElement("div");
    lockOverlay.className = "upgrade-lock-overlay hidden";

    const lockTitle = document.createElement("strong");
    lockTitle.className = "upgrade-lock-title";
    lockTitle.textContent = "Locked - Purchase previous upgrades first";

    const lockRequired = document.createElement("span");
    lockRequired.className = "upgrade-lock-required";

    lockOverlay.append(lockTitle, lockRequired);

    const button = document.createElement("button");
    button.className = "primary";
    button.textContent = "Buy";
    button.addEventListener("click", () => runtime.actions.buyUpgrade(upgrade.id));

    card.append(icon, title, description, levelText, effectText, costText, requiredText, reason, lockOverlay, button);
    refs.upgradeCardsGrid.appendChild(card);

    runtime.upgradeDom.set(upgrade.id, {
      category: upgrade.category,
      card,
      levelText,
      costText,
      requiredText,
      reason,
      lockOverlay,
      lockRequired,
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
            <strong id="achievements-overall-count">0 / 0 tiers claimed</strong>
            <span id="achievements-overall-pct">0%</span>
          </div>
          <div class="achievements-overall-bar">
            <div id="achievements-overall-fill" class="achievements-overall-fill"></div>
          </div>
          <div class="achievements-overall-line">
            <span>Claimable: <strong id="achievements-claimable-count">0</strong></span>
            <span>Total Achievement VB Earned: <strong id="achievements-total-vb-earned">0</strong></span>
          </div>
        </div>
      </header>
      <div class="achievement-filters">
        <button type="button" data-achievement-filter="all" class="active">All</button>
        <button type="button" data-achievement-filter="claimable">Claimable</button>
        <button type="button" data-achievement-filter="completed">Completed</button>
      </div>
      <div id="achievement-grid" class="achievement-grid"></div>
    </section>
  `;

  refs.achievementOverallCount = refs.achievementItems.querySelector("#achievements-overall-count");
  refs.achievementOverallPct = refs.achievementItems.querySelector("#achievements-overall-pct");
  refs.achievementOverallFill = refs.achievementItems.querySelector("#achievements-overall-fill");
  refs.achievementClaimableCount = refs.achievementItems.querySelector("#achievements-claimable-count");
  refs.achievementTotalVBEarned = refs.achievementItems.querySelector("#achievements-total-vb-earned");
  refs.achievementGrid = refs.achievementItems.querySelector("#achievement-grid");
  refs.achievementFilterButtons = Array.from(refs.achievementItems.querySelectorAll("[data-achievement-filter]"));

  runtime.achievementFilter = "all";
  runtime.achievementRenderKey = "";
  for (const button of refs.achievementFilterButtons) {
    button.addEventListener("click", () => {
      runtime.achievementFilter = button.dataset.achievementFilter ?? "all";
      for (const btn of refs.achievementFilterButtons) {
        btn.classList.toggle("active", btn === button);
      }
      runtime.achievementRenderKey = "";
      if (runtime.lastRenderedState) {
        renderAchievementsTab(runtime.lastRenderedState);
      }
    });
  }

  refs.achievementGrid?.addEventListener("click", (event) => {
    const target = event.target;
    if (!(target instanceof Element)) {
      return;
    }

    const button = target.closest("button[data-achievement-id]");
    if (!(button instanceof HTMLButtonElement) || button.disabled) {
      return;
    }

    const achievementId = String(button.dataset.achievementId ?? "").trim();
    if (!achievementId) {
      return;
    }

    const tierRaw = button.dataset.tier;
    const tier = tierRaw === undefined ? null : Math.floor(toFiniteNumber(tierRaw, Number.NaN));
    runtime.actions.claimAchievement(
      achievementId,
      Number.isFinite(tier) && tier > 0 ? tier : null
    );
  });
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
    reel.textContent = meta?.symbol ?? "?";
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
      <span>${formatClockTime(entry.ts)} | ${entry.game === "exchange" ? "Amount" : "Bet"}: ${formatNumber(entry.bet)}${entry.game === "exchange" ? " VB" : ""}</span>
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

function getCasinoVBConversionUiState(state) {
  const vbBalance = round2(Math.max(0, safeNumber(state?.currencies?.vb, 0)));
  const rawInput = refs.casinoVBConvertInput ? refs.casinoVBConvertInput.value : "";
  const parsed = toFiniteNumber(rawInput, Number.NaN);
  const hasValidFiniteInput = Number.isFinite(parsed);
  const roundedAmount = hasValidFiniteInput ? round2(parsed) : 0;

  let reason = "";
  let valid = true;
  if (!hasValidFiniteInput || rawInput === "") {
    valid = false;
    reason = "Enter an amount.";
  } else if (roundedAmount <= 0) {
    valid = false;
    reason = "Amount must be greater than 0.";
  } else if (roundedAmount < 1) {
    valid = false;
    reason = "Minimum conversion is 1 VB.";
  } else if (roundedAmount > vbBalance) {
    valid = false;
    reason = "Not enough VB.";
  }

  return {
    vbBalance,
    amount: roundedAmount,
    chipsGained: roundedAmount,
    valid,
    reason
  };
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

  if (refs.casinoExchangeVbBalance) {
    refs.casinoExchangeVbBalance.textContent = formatNumber(state.currencies.vb);
  }
  if (refs.casinoExchangeChipsBalance) {
    refs.casinoExchangeChipsBalance.textContent = formatNumber(state.currencies.chips);
  }
  const exchangeUi = getCasinoVBConversionUiState(state);
  if (refs.casinoVBConvertPreview) {
    const previewReason = exchangeUi.valid ? "" : ` (${exchangeUi.reason})`;
    refs.casinoVBConvertPreview.textContent = `You will receive: ${formatNumber(exchangeUi.chipsGained)} Chips | Rate: 1 VB = 1 Chip${previewReason}`;
  }
  if (refs.casinoVBConvertBtn) {
    refs.casinoVBConvertBtn.disabled = !exchangeUi.valid || runtime.casinoVBToChipsModalOpen;
  }
  if (refs.casinoVBConvertInput) {
    refs.casinoVBConvertInput.max = exchangeUi.vbBalance.toFixed(2);
  }
  if (refs.casinoVBMaxBtn) {
    refs.casinoVBMaxBtn.disabled = exchangeUi.vbBalance < 1 || runtime.casinoVBToChipsModalOpen;
  }
  if (refs.casinoVBHalfBtn) {
    refs.casinoVBHalfBtn.disabled = exchangeUi.vbBalance < 1 || runtime.casinoVBToChipsModalOpen;
  }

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
        item.iconPath ?? item.icon ?? "/assets/ui/vbuck-img-2.o.png",
        "/assets/ui/vbuck-img-2.o.png"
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
    const unlocked = isChestUnlocked(state, chest.id);
    const unlockRequirement = getChestUnlockRequirement(chest.id);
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

    if (!unlocked) {
      const requirementText = unlockRequirement
        ? `Unlock at: Level ${formatNumber(unlockRequirement.level)} (${unlockRequirement.prestigeName})`
        : "Unlock requirement not met.";
      entry.lockOverlay.classList.remove("hidden");
      entry.lockRequirement.textContent = requirementText;
      entry.overlay.classList.add("hidden");
      entry.overlayBar.style.width = "0%";
      entry.buyButton.disabled = true;
      entry.buyButton.textContent = "Locked";
      entry.reason.textContent = requirementText;
      ownedEntry.openButton.disabled = true;
      ownedEntry.openButton.textContent = `Locked (${chest.name})`;
      continue;
    }

    entry.lockOverlay.classList.add("hidden");
    entry.lockRequirement.textContent = "";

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
    const orderLock = getUpgradeOrderLockInfo(state, upgrade.id);
    const isOrderLocked = Boolean(orderLock.locked && orderLock.requiredUpgrade);
    const reason = getUpgradeFailureReason(state, upgrade);
    const isActiveCategory = upgrade.category === runtime.upgradesActiveCategory;
    const isMaxed = ownedLevel >= upgrade.maxLevel;
    const levelLabel = upgrade.requiredLevel >= MAX_LEVEL
      ? `${MAX_LEVEL} (MAX)`
      : formatNumber(upgrade.requiredLevel);

    entry.card.classList.toggle("hidden", !isActiveCategory);
    entry.card.classList.toggle("is-locked", reason === "Requires Prestige" || isOrderLocked);
    entry.card.classList.toggle("is-order-locked", isOrderLocked);
    entry.card.classList.toggle("is-maxed", isMaxed);
    entry.card.title = buildUpgradeTooltip(upgrade, state, ownedLevel);
    entry.requiredText.textContent = `Requires Level: ${levelLabel}`;

    if (isOrderLocked) {
      entry.lockOverlay.classList.remove("hidden");
      entry.lockRequired.textContent = `Requires: ${orderLock.requiredUpgrade.name} (Level ${formatNumber(orderLock.ownedLevel)}/${formatNumber(orderLock.maxLevel)})`;
    } else {
      entry.lockOverlay.classList.add("hidden");
      entry.lockRequired.textContent = "";
    }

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

function getAchievementCategoryStatusKey(status) {
  if (!status) {
    return "in_progress";
  }
  if (status.completed) {
    return "completed";
  }
  if (status.claimable) {
    return "claimable";
  }
  return "in_progress";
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

function formatAchievementNextTarget(status) {
  if (!status?.nextTier) {
    return "Completed";
  }
  if (status.progressType === "prestige") {
    return status.nextTier.milestoneName;
  }
  return formatNumber(status.nextTier.target);
}

function getAchievementProgressLine(status) {
  if (!status) {
    return "-";
  }
  if (status.progressType === "prestige") {
    const nextLabel = status.nextTier
      ? status.nextTier.milestoneName
      : "All milestone tiers claimed";
    return `Unlocked: ${formatNumber(status.unlockedTierCount)} / ${formatNumber(status.totalTiers)} | Next: ${nextLabel}`;
  }
  return `${formatNumber(status.progressValue)} / ${formatAchievementNextTarget(status)}`;
}

function renderAchievementTierTarget(category, tier) {
  if (category.progressType === "prestige") {
    return tier.milestoneName;
  }
  return formatNumber(tier.target);
}

function renderAchievementTierList(state, category, status) {
  const tierStatuses = getAchievementTierStatuses(state, category.id);
  return tierStatuses.map((tierState) => {
    const statusLabel = tierState.status === "claimed"
      ? "Claimed"
      : tierState.status === "claimable"
        ? "Claimable"
        : "Locked";
    const claimButton = tierState.status === "claimable"
      ? `<button type="button" class="primary achievement-tier-claim-btn" data-achievement-id="${category.id}" data-tier="${tierState.tierIndex}">Claim</button>`
      : "";
    return `
      <div class="achievement-tier-row achievement-tier-${tierState.status}">
        <span class="achievement-tier-label">Lv.${tierState.tierIndex}</span>
        <span class="achievement-tier-target">${renderAchievementTierTarget(category, tierState)}</span>
        <span class="achievement-tier-reward">+${formatNumber(tierState.rewardVB)} VB</span>
        <span class="achievement-status-badge ${tierState.status}">${statusLabel}</span>
        ${claimButton}
      </div>
    `;
  }).join("");
}

function renderAchievementsTab(state) {
  if (!refs.achievementGrid) {
    return;
  }

  const catalog = getAchievementCatalog();
  const rows = catalog.map((category) => {
    const status = getAchievementCategoryStatus(state, category.id);
    return {
      category,
      status,
      statusKey: getAchievementCategoryStatusKey(status)
    };
  });

  const totalTierCount = rows.reduce((sum, row) => sum + (row.status?.totalTiers ?? 0), 0);
  const claimedTierCount = rows.reduce((sum, row) => sum + (row.status?.claimedTier ?? 0), 0);
  const completionRatio = totalTierCount <= 0 ? 0 : clamp(claimedTierCount / totalTierCount, 0, 1);
  const claimableCount = getClaimableAchievementCount(state);

  refs.achievementOverallCount.textContent = `${formatNumber(claimedTierCount)} / ${formatNumber(totalTierCount)} tiers claimed`;
  refs.achievementOverallPct.textContent = `${formatNumber(completionRatio * 100)}%`;
  refs.achievementOverallFill.style.width = `${Math.round(completionRatio * 100)}%`;
  if (refs.achievementClaimableCount) {
    refs.achievementClaimableCount.textContent = formatNumber(claimableCount);
  }
  if (refs.achievementTotalVBEarned) {
    refs.achievementTotalVBEarned.textContent = formatNumber(safeNumber(state.stats.totalVBFromAchievementRewards, 0));
  }

  const filteredRows = rows
    .filter((row) => achievementPassesFilter(row.statusKey))
    .sort((left, right) => {
      const statusDiff = achievementStatusRank(left.statusKey) - achievementStatusRank(right.statusKey);
      if (statusDiff !== 0) {
        return statusDiff;
      }
      const leftProgress = safeNumber(left.status?.nextTier?.target, Number.POSITIVE_INFINITY);
      const rightProgress = safeNumber(right.status?.nextTier?.target, Number.POSITIVE_INFINITY);
      if (leftProgress !== rightProgress) {
        return leftProgress - rightProgress;
      }
      return left.category.name.localeCompare(right.category.name);
    });

  const renderKey = [
    runtime.achievementFilter,
    ...rows.map((row) => {
      const status = row.status ?? {};
      return [
        row.category.id,
        safeNumber(status.claimedTier, 0),
        safeNumber(status.unlockedTierCount, 0),
        safeNumber(status.progressValue, 0),
        status.nextTier?.tierIndex ?? 0,
        status.nextTierUnlocked ? 1 : 0,
        row.statusKey
      ].join(":");
    })
  ].join("|");

  if (runtime.achievementRenderKey === renderKey) {
    return;
  }
  runtime.achievementRenderKey = renderKey;

  refs.achievementGrid.innerHTML = "";
  if (filteredRows.length === 0) {
    refs.achievementGrid.innerHTML = `<p class="card-meta">No categories in this filter.</p>`;
    return;
  }

  for (const row of filteredRows) {
    const { category, status, statusKey } = row;
    const progressPercent = status?.completed
      ? 100
      : status?.nextTierUnlocked
        ? 100
        : status?.progressType === "prestige"
          ? Math.round(clamp(
            safeNumber(status?.unlockedTierCount, 0) / Math.max(1, safeNumber(status?.nextTier?.tierIndex, 1)),
            0,
            1
          ) * 100)
          : Math.round(clamp(
            safeNumber(status?.progressValue, 0) / Math.max(1, safeNumber(status?.nextTier?.target, 1)),
            0,
            1
          ) * 100);

    const card = document.createElement("article");
    card.className = `achievement-card achievement-${statusKey}`;
    card.innerHTML = `
      <div class="achievement-card-header">
        <h4>${category.name}</h4>
        <span class="achievement-status-badge ${statusKey}">${
          statusKey === "claimable" ? "Claimable" : statusKey === "completed" ? "Completed" : "In Progress"
        }</span>
      </div>
      <p class="achievement-progress-text">${getAchievementProgressLine(status)}</p>
      <div class="achievement-progress-bar">
        <div class="achievement-progress-fill" style="width:${progressPercent}%"></div>
      </div>
      <div class="achievement-next-tier">
        <span>Next Tier: ${
          status?.nextTier
            ? `Lv.${status.nextTier.tierIndex} | Target ${formatAchievementNextTarget(status)} | +${formatNumber(status.nextTier.rewardVB)} VB`
            : "Completed"
        }</span>
        <button type="button" class="primary achievement-claim-btn" data-achievement-id="${category.id}" data-tier="${status?.nextTier?.tierIndex ?? ""}" ${
          status?.claimable ? "" : "disabled"
        }>${status?.claimable ? "Claim" : status?.completed ? "Completed" : "Locked"}</button>
      </div>
      <details class="achievement-tier-details">
        <summary>Tier Details</summary>
        <div class="achievement-tier-list">
          ${renderAchievementTierList(state, category, status)}
        </div>
      </details>
    `;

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
    payload?.item?.iconPath ?? payload?.item?.icon ?? "/assets/ui/vbuck-img-2.o.png",
    "/assets/ui/vbuck-img-2.o.png"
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

function bindCoreHandlers() {
  if (runtime.coreHandlersBound) {
    return;
  }

  refs.continueBtn?.addEventListener("click", () => runtime.actions.continueGame());
  refs.newGameBtn?.addEventListener("click", () => runtime.actions.requestNewGameConfirmation());
  refs.importSaveBtn?.addEventListener("click", () => openImportSaveModal());
  refs.exportSaveBtn?.addEventListener("click", () => runtime.actions.exportSave());
  refs.resetSaveBtn?.addEventListener("click", () => runtime.actions.requestResetSaveConfirmation());
  refs.startSettingsBtn?.addEventListener("click", () => runtime.actions.openSettingsShortcut());

  refs.offlineCollectBtn?.addEventListener("click", () => runtime.actions.collectOfflineEarnings());
  refs.offlineDismissBtn?.addEventListener("click", () => runtime.actions.dismissOfflineEarnings());

  refs.modalBackdrop?.addEventListener("click", (event) => {
    if (event.target === refs.modalBackdrop) {
      closeModal();
    }
  });
  refs.modalCancelBtn?.addEventListener("click", () => closeModal());
  refs.modalInput?.addEventListener("input", () => {
    updateModalConfirmState();
  });
  refs.modalCheckbox?.addEventListener("change", () => {
    updateModalConfirmState();
  });
  refs.modalConfirmBtn?.addEventListener("click", () => {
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
  runtime.coreHandlersBound = true;
}

function bindEvents() {
  for (const button of refs.tabButtons) {
    button.addEventListener("click", () => {
      const targetTab = button.dataset.tab;
      setTab(targetTab);
      runtime.actions.setActiveTab(targetTab);
    });
  }

  refs.earnVbuckClick?.addEventListener("click", () => runtime.actions.clickVBuck());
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
  refs.casinoVBConvertBtn?.addEventListener("click", () => {
    if (runtime.casinoVBToChipsModalOpen) {
      return;
    }
    runtime.actions.convertVBToChips(refs.casinoVBConvertInput?.value ?? "");
  });
  refs.casinoVBMaxBtn?.addEventListener("click", () => {
    const state = runtime.lastRenderedState;
    const vb = round2(Math.max(0, safeNumber(state?.currencies?.vb, 0)));
    if (refs.casinoVBConvertInput) {
      refs.casinoVBConvertInput.value = vb.toFixed(2);
      refs.casinoVBConvertInput.dispatchEvent(new Event("input", { bubbles: true }));
    }
  });
  refs.casinoVBHalfBtn?.addEventListener("click", () => {
    const state = runtime.lastRenderedState;
    const vb = round2(Math.max(0, safeNumber(state?.currencies?.vb, 0)));
    const half = round2(vb / 2);
    if (refs.casinoVBConvertInput) {
      refs.casinoVBConvertInput.value = half.toFixed(2);
      refs.casinoVBConvertInput.dispatchEvent(new Event("input", { bubbles: true }));
    }
  });
  refs.casinoVBConvertInput?.addEventListener("keydown", (event) => {
    if (event.key !== "Enter") {
      return;
    }
    event.preventDefault();
    if (refs.casinoVBConvertBtn?.disabled) {
      return;
    }
    runtime.actions.convertVBToChips(refs.casinoVBConvertInput?.value ?? "");
  });
  refs.casinoVBConvertInput?.addEventListener("input", () => {
    if (!runtime.lastRenderedState) {
      return;
    }
    const exchangeUi = getCasinoVBConversionUiState(runtime.lastRenderedState);
    if (refs.casinoVBConvertBtn) {
      refs.casinoVBConvertBtn.disabled = !exchangeUi.valid || runtime.casinoVBToChipsModalOpen;
    }
    if (refs.casinoVBConvertPreview) {
      const previewReason = exchangeUi.valid ? "" : ` (${exchangeUi.reason})`;
      refs.casinoVBConvertPreview.textContent = `You will receive: ${formatNumber(exchangeUi.chipsGained)} Chips | Rate: 1 VB = 1 Chip${previewReason}`;
    }
  });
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

  refs.shopDiscountToggle?.addEventListener("click", () => {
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

}

function subscribeToEvents() {
  if (runtime.eventSubscriptionsBound) {
    return;
  }

  subscribe("notify", (payload) => {
    if (!payload?.message) {
      return;
    }
    pushToast(payload.message, payload.type ?? "info");
  });

  subscribe("state:updated", (payload) => {
    const state = payload?.state ?? runtime.lastRenderedState;
    if (!state) {
      return;
    }
    updateHud(state);
  });

  subscribe("prestige:completed", () => {
    const state = runtime.lastRenderedState;
    if (state) {
      updateHud(state);
    }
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

  subscribe("achievements:recompute", () => {
    if (runtime.currentTab === "achievements" && runtime.lastRenderedState) {
      renderAchievementsTab(runtime.lastRenderedState);
    }
  });

  subscribe("modal:confirm", (payload) => {
    openModal({
      mode: payload?.mode ?? "confirm",
      title: payload.title ?? "Confirm",
      message: payload.message ?? "",
      confirmLabel: payload.confirmLabel ?? "Confirm",
      cancelLabel: payload.cancelLabel ?? "Cancel",
      context: payload?.context ?? "",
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

  runtime.eventSubscriptionsBound = true;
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
  runtime.casinoVBToChipsModalOpen = false;
  runtime.lastRenderedState = null;
  runtime.coreHandlersBound = false;
  runtime.eventSubscriptionsBound = false;
  cacheRefs();
  setImageSourceWithFallback(refs.earnVbuckClick, "assets/ui/vbuck-img-2.o.png", "/assets/ui/vbuck-img-2.o.png");
  populateAutoOpenChestOptions();
  bindCoreHandlers();
  subscribeToEvents();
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

export function updateHud(state) {
  if (!state) {
    return;
  }

  refs.headerVb.textContent = formatNumber(state.currencies.vb);
  refs.headerChips.textContent = formatNumber(state.currencies.chips);

  const prestigeCount = Math.max(0, Math.floor(safeNumber(state.prestige?.count, 0)));
  const prestigePoints = Math.max(0, Math.floor(safeNumber(state.prestige?.points, 0)));
  const prestigeXpMult = Math.max(1, safeNumber(state.prestige?.xpMultiplier, 1));
  const prestigePreview = getPrestigePreview(state);
  const prestigeName = prestigePreview.currentMilestoneName || "None";

  refs.headerPrestige.textContent = formatNumber(prestigeCount);
  if (refs.headerPrestigeName) {
    refs.headerPrestigeName.textContent = prestigeName;
  }
  if (refs.headerPrestigePoints) {
    refs.headerPrestigePoints.textContent = formatNumber(prestigePoints);
  }
  if (refs.headerPrestigeXpMult) {
    refs.headerPrestigeXpMult.textContent = `x${formatNumber(prestigeXpMult)}`;
  }

  const xp = getXpProgressFromState(state);
  refs.headerLevel.textContent = String(xp.level);
  if (xp.atMaxLevel) {
    refs.headerXpLabel.textContent = `XP: ${formatNumber(xp.totalXp)} | Next Level: MAX`;
    refs.headerXpFill.style.width = "100%";
  } else {
    refs.headerXpLabel.textContent = `XP: ${formatNumber(xp.totalXp)} | Next Level: ${formatNumber(xp.nextThreshold)}`;
    refs.headerXpFill.style.width = `${Math.round(xp.ratio * 100)}%`;
  }
  const xpTooltip = `Upgrade XP Mult: x${formatNumber(xp.upgradeXpMult)}\nPrestige XP Mult: x${formatNumber(xp.prestigeXpMult)}\nAchievement XP Mult: x${formatNumber(xp.achievementXpMult)}\nTotal: x${formatNumber(xp.totalXpMult)}`;
  refs.headerXpFill.title = xpTooltip;
  if (refs.headerXpBar) {
    refs.headerXpBar.title = xpTooltip;
  }
}

export function render(state, context = {}) {
  runtime.lastRenderedState = state;
  document.body.classList.toggle("animations-off", !state.settings.animations);
  updateHud(state);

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
  refs.prestigeCount.textContent = formatNumber(prestigePreview.prestigeCount);
  refs.prestigePoints.textContent = formatNumber(prestigePreview.prestigePoints);
  refs.prestigePointsGain.textContent = formatNumber(prestigePreview.pointsGained);
  refs.prestigeXpMult.textContent = `x${formatNumber(prestigePreview.currentXpMultiplier)}`;
  refs.prestigeNextXpMult.textContent = `x${formatNumber(prestigePreview.nextXpMultiplier)}`;
  refs.prestigeStatusLine.textContent = prestigePreview.nextMilestoneName
    ? `Current: ${prestigePreview.currentMilestoneName}. Next milestone at Level ${formatNumber(prestigePreview.nextMilestoneLevel)} (${prestigePreview.nextMilestoneName}).`
    : `Current: ${prestigePreview.currentMilestoneName}. All prestige milestones unlocked.`;
  refs.prestigeBtn.disabled = false;
  refs.prestigeBtn.textContent = "View Milestones";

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

## src/save.js

```js
import {
  AUTOSAVE_MS,
  MAX_LEVEL,
  SAVE_BACKUP_KEY,
  SAVE_KEY,
  VERSION
} from "./config.js";
import { ACHIEVEMENT_CATALOG, CHEST_IDS, UPGRADE_CATALOG } from "./data.js";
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
const MIGRATION_REQUIRED_ROOT_KEYS = REQUIRED_ROOT_KEYS.filter(
  (key) => key !== "upgrades" && key !== "achievements" && key !== "prestige"
);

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
  "xp.total",
  "xp.level",
  "xp.totalXpEarned",
  "settings.soundVolume",
  "settings.autoSellThreshold",
  "settings.autoOpenIntervalMs",
  "stats.totalClicks",
  "stats.totalChestsBought",
  "stats.totalUpgradesBought",
  "stats.casinoGamesWon",
  "stats.totalVBEarnedLifetime",
  "stats.totalWeaponsEarned",
  "stats.totalWeaponsSold",
  "stats.totalMythicsEarned",
  "stats.totalCasinoWagered",
  "stats.totalVBFromAchievementRewards",
  "stats.totalChestsOpened",
  "stats.totalDrops",
  "stats.totalVBSpent",
  "stats.totalChipsWagered",
  "stats.totalOfflineVB",
  "stats.totalVBEarnedFromLevelRewards",
  "stats.totalVBEarnedFromSales",
  "stats.totalChipsFromConversions",
  "stats.totalVBConvertedToChips",
  "stats.totalChipsFromVBConversion",
  "stats.totalConversionsVBToChipsCount",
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

  if (state.achievements.claimed && typeof state.achievements.claimed === "object" && !Array.isArray(state.achievements.claimed)) {
    for (const category of ACHIEVEMENT_CATALOG) {
      const rawTier = toFiniteNumber(state.achievements.claimed[category.id], Number.NaN);
      if (!Number.isFinite(rawTier)) {
        errors.push(`achievements.claimed.${category.id} must be numeric.`);
        continue;
      }
      const tier = Math.floor(rawTier);
      if (tier < 0 || tier > category.tiers.length) {
        errors.push(`achievements.claimed.${category.id} must be between 0 and ${category.tiers.length}.`);
      }
    }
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
  if (typeof state.meta?.migratedXpThresholds_v2 !== "boolean") {
    errors.push("meta.migratedXpThresholds_v2 must be a boolean.");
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

  if (!state.prestige || typeof state.prestige !== "object" || Array.isArray(state.prestige)) {
    errors.push("prestige must be an object.");
  } else {
    if (!state.prestige.unlockedMilestones || typeof state.prestige.unlockedMilestones !== "object" || Array.isArray(state.prestige.unlockedMilestones)) {
      errors.push("prestige.unlockedMilestones must be an object.");
    }
    if (!state.prestige.unlockedChestTiers || typeof state.prestige.unlockedChestTiers !== "object" || Array.isArray(state.prestige.unlockedChestTiers)) {
      errors.push("prestige.unlockedChestTiers must be an object.");
    }
    if ("lastMilestoneName" in state.prestige) {
      const name = state.prestige.lastMilestoneName;
      if (!(name === null || typeof name === "string")) {
        errors.push("prestige.lastMilestoneName must be string or null.");
      }
    }
  }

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
  const candidateXp = candidate.xp && typeof candidate.xp === "object" && !Array.isArray(candidate.xp)
    ? candidate.xp
    : {};
  const candidatePrestige = candidate.prestige && typeof candidate.prestige === "object" && !Array.isArray(candidate.prestige)
    ? candidate.prestige
    : {};

  const changed = saveVersion.text !== VERSION
    || !("pendingOfflineVB" in (candidate.meta ?? {}))
    || !("pendingOfflineSeconds" in (candidate.meta ?? {}))
    || !("pendingOfflineMultiplier" in (candidate.meta ?? {}))
    || !("lastTickAt" in (candidate.meta ?? {}))
    || !("clockWarningShownAt" in (candidate.meta ?? {}))
    || !("migratedXpThresholds_v2" in (candidate.meta ?? {}))
    || !("playtimeMs" in (candidate.meta ?? {}))
    || !("sessionStartedAt" in (candidate.meta ?? {}))
    || !("baseVbPerSecond" in (candidate.rates ?? {}))
    || !("total" in candidateXp)
    || !("totalXpEarned" in candidateXp)
    || !("totalOfflineVB" in (candidate.stats ?? {}))
    || !("totalVBEarnedFromLevelRewards" in (candidate.stats ?? {}))
    || !("totalDrops" in (candidate.stats ?? {}))
    || !("totalVBEarnedFromSales" in (candidate.stats ?? {}))
    || !("totalChipsFromConversions" in (candidate.stats ?? {}))
    || !("totalVBConvertedToChips" in (candidate.stats ?? {}))
    || !("totalChipsFromVBConversion" in (candidate.stats ?? {}))
    || !("totalConversionsVBToChipsCount" in (candidate.stats ?? {}))
    || !("totalXPFromClicks" in (candidate.stats ?? {}))
    || !("totalXPFromChests" in (candidate.stats ?? {}))
    || !("totalXPFromCasino" in (candidate.stats ?? {}))
    || !("totalChestsBought" in (candidate.stats ?? {}))
    || !("totalUpgradesBought" in (candidate.stats ?? {}))
    || !("casinoGamesWon" in (candidate.stats ?? {}))
    || !("totalVBEarnedLifetime" in (candidate.stats ?? {}))
    || !("totalWeaponsEarned" in (candidate.stats ?? {}))
    || !("totalWeaponsSold" in (candidate.stats ?? {}))
    || !("totalMythicsEarned" in (candidate.stats ?? {}))
    || !("totalCasinoWagered" in (candidate.stats ?? {}))
    || !("totalVBFromAchievementRewards" in (candidate.stats ?? {}))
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
    || !("prestige" in (candidate ?? {}))
    || !("count" in candidatePrestige)
    || !("points" in candidatePrestige)
    || !("xpMultiplier" in candidatePrestige)
    || !("unlockedMilestones" in candidatePrestige)
    || !("unlockedChestTiers" in candidatePrestige)
    || !("lastMilestoneName" in candidatePrestige)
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
    || Math.floor(toFiniteNumber(candidate.xp?.level, 1)) > MAX_LEVEL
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

