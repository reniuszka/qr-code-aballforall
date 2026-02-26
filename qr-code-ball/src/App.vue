<template>
  <div>
    <div v-html="svgString" aria-hidden="true"></div>

    <div style="margin-top: 12px">
      <button @click="downloadSVG">Download SVG</button>
      <button @click="downloadPNG">Download PNG (300dpi)</button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from "vue";
import QRCode from "qrcode";

const url =
  "https://aballforall.com/a-ball-for-all-2026-event-with-30-countries.html";

const svgString = ref<string>("");

// Opcje - dostosuj
const EC = "Q"; // 'L'|'M'|'Q'|'H'
const MARGIN = 4; // quiet zone
const PNG_WIDTH_PX = 354; // ~3 cm @300dpi -> 1.18in*300 ≈ 354px

async function generateSvg() {
  svgString.value = await QRCode.toString(url, {
    type: "svg",
    errorCorrectionLevel: EC,
    margin: MARGIN,
    color: { dark: "#000000", light: "#FFFFFF" },
  });
}

async function downloadSVG() {
  const blob = new Blob([svgString.value], { type: "image/svg+xml" });
  const a = document.createElement("a");
  a.href = URL.createObjectURL(blob);
  a.download = "qr-aball-2026.svg";
  a.click();
  URL.revokeObjectURL(a.href);
}

async function downloadPNG() {
  const dataUrl = await QRCode.toDataURL(url, {
    errorCorrectionLevel: EC,
    margin: MARGIN,
    width: PNG_WIDTH_PX,
    color: { dark: "#000000", light: "#FFFFFF" },
  });
  const a = document.createElement("a");
  a.href = dataUrl;
  a.download = "qr-aball-2026.png";
  a.click();
}

onMounted(generateSvg);
</script>
