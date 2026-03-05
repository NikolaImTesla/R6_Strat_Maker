<script setup>
import { computed, ref, watch, nextTick, onMounted } from 'vue';

const mappath = '../public/maps/';

const R6Maps = ref([
  { name: 'bank', files: ['1.jpg', '2.jpg', '3.jpg', '4.jpg'] },
  { name: 'border', files: ['1.jpg', '2.jpg', '3.jpg'] },
  { name: 'chalet', files: ['1.jpg', '2.jpg', '3.jpg', '4.jpg'] },
  { name: 'closequarter', files: ['1.jpg', '2.jpg'] },
  { name: 'clubhouse', files: ['1.jpg', '2.jpg', '3.jpg', '4.jpg'] },
  { name: 'coastline', files: ['1.jpg', '2.jpg', '3.jpg'] },
  { name: 'consulate', files: ['1.jpg', '2.jpg', '3.jpg', '4.jpg'] },
  { name: 'district', files: ['1.jpg'] },
  { name: 'emeraldplains', files: ['1.jpg', '2.jpg', '3.jpg'] },
  { name: 'favela', files: ['1.jpg', '2.jpg', '3.jpg', '4.jpg', '5.jpg'] },
  { name: 'fortress', files: ['1.jpg', '2.jpg', '3.jpg'] },
  { name: 'hereford', files: ['1.jpg', '2.jpg', '3.jpg', '4.jpg', '5.jpg'] },
  { name: 'house', files: ['1.jpg', '2.jpg', '3.jpg', '4.jpg'] },
  { name: 'kafe', files: ['1.jpg', '2.jpg', '3.jpg', '4.jpg'] },
  { name: 'kanal', files: ['1.jpg', '2.jpg', '3.jpg', '4.jpg', '5.jpg'] },
  { name: 'lair', files: ['1.jpg', '2.jpg', '3.jpg', '4.jpg'] },
  { name: 'nighthavenlabs', files: ['1.jpg', '2.jpg', '3.jpg', '4.jpg'] },
  { name: 'oregon', files: ['1.jpg', '2.jpg', '3.jpg', '4.jpg', '5.jpg'] },
  { name: 'outback', files: ['1.jpg', '2.jpg', '3.jpg'] },
  { name: 'plane', files: ['1.jpg', '2.jpg', '3.jpg', '4.jpg'] },
  { name: 'skyscraper', files: ['1.jpg', '2.jpg', '3.jpg'] },
  { name: 'stadiumalpha', files: ['1.jpg', '2.jpg', '3.jpg', '4.jpg', '5.jpg'] },
  { name: 'stadiumbravo', files: ['1.jpg', '2.jpg', '3.jpg', '4.jpg'] },
  { name: 'themepark', files: ['1.jpg', '2.jpg', '3.jpg'] },
  { name: 'villa', files: ['1.jpg', '2.jpg', '3.jpg', '4.jpg', '5.jpg'] },
  { name: 'yacht', files: ['1.jpg', '2.jpg', '3.jpg', '4.jpg', '5.jpg'] },
]);

const operatorPath = '../public/operator/';
const operators = ref([
  { name: 'Solid Snake', pic: 'r6s-operators-badge-solidsnake.avif', atk: true },
  { name: 'Denari', pic: 'r6s-operators-badge-denari.png', atk: false },
  { name: 'Rauora', pic: 'r6s-operators-badge-rauora.avif', atk: true },
  { name: 'Skopos', pic: 'r6s-operators-badge-skopos.avif', atk: false },
  { name: 'Striker', pic: 'r6s-operators-badge-striker.avif', atk: true },
  { name: 'Sentry', pic: 'r6s-operators-badge-sentry.avif', atk: false },
  { name: 'Deimos', pic: 'r6s-operators-badge-deimos.avif', atk: true },
  { name: 'Tubaro', pic: 'r6s-operators-badge-tubarao.avif', atk: false },
  { name: 'Ram', pic: 'r6s-operators-badge-ram.avif', atk: true },
  { name: 'Fenrir', pic: 'r6s-operators-badge-fenrir.avif', atk: false },
  { name: 'Brava', pic: 'r6s-operators-badge-brava.avif', atk: true },
  { name: 'Solis', pic: 'r6s-operators-badge-solis.png', atk: false },
  { name: 'Grim', pic: 'r6s-operators-badge-grim.avif', atk: true },
  { name: 'Sens', pic: 'r6s-operators-badge-sens.avif', atk: true },
  { name: 'Azami', pic: 'r6s-operators-badge-azami.avif', atk: false },
  { name: 'Thorn', pic: 'r6s-operators-badge-thorn.avif', atk: false },
  { name: 'Osa', pic: 'r6s-operators-badge-osa.avif', atk: true },
  { name: 'Thunderbird', pic: 'r6s-operators-badge-thunderbird.avif', atk: false },
  { name: 'Flores', pic: 'Y6S1_BADGE_Flores_L.avif', atk: true },
  { name: 'Aruni', pic: 'Y5S4_BADGE_Aruni_L.png', atk: false },
  { name: 'Zero', pic: 'Y5S3_BADGE_Zero_L.png', atk: true },
  { name: 'Ace', pic: 'Y5S2_BADGE_Ace_L.avif', atk: true },
  { name: 'Melusi', pic: 'Y5S2_BADGE_Melusi_L.png', atk: false },
  { name: 'Oryx', pic: 'Y5S1_BADGE_Oryx_L.avif', atk: false },
  { name: 'Iana', pic: 'Y5S1_BADGE_Iana_L.avif', atk: true },
  { name: 'Wamai', pic: 'Y4S4_BADGE_Wamai_L.png', atk: false },
  { name: 'Kali', pic: 'Y4S4_BADGE_Kali_L.avif', atk: true },
  { name: 'Amaru', pic: 'Y4S3_BADGE_Amaru_L.png', atk: true },
  { name: 'Goyo', pic: 'Y4S3_BADGE_Goyo_L.avif', atk: false },
  { name: 'Nokk', pic: 'Y4S2_BADGE_Nokk_L.avif', atk: true },
  { name: 'Warden', pic: 'Y4S2_BADGE_Warden_L.avif', atk: false },
  { name: 'Mozzie', pic: 'Y4S1_BADGE_Mozzie_L.png', atk: false },
  { name: 'Gridlock', pic: 'Y4S1_BADGE_Gridlock_LL.png', atk: true },
  { name: 'Nomad', pic: 'Y3S4_BADGE_Nomad_L.avif', atk: true },
  { name: 'Kaid', pic: 'Y3S4_BADGE_Kaid.png', atk: false },
  { name: 'Clash', pic: 'Y3S3_BADGE_Clash_L.png', atk: false },
  { name: 'Maverick', pic: 'Y3S3_BADGE_Maverick_L.avif', atk: true },
  { name: 'Meastro', pic: 'Y3S2_BADGE_Maestro_L.avif', atk: false },
  { name: 'Alibi', pic: 'Y3S2_BADGE_Alibi_L.png', atk: false },
  { name: 'Lion', pic: 'Y3S1_BADGE_Lion_L.png', atk: true },
  { name: 'Finka', pic: 'Y3S1_BADGE_Finka_L.avif', atk: true },
  { name: 'Vigil', pic: 'Y2S4_BADGE_Vigil_L.png', atk: false },
  { name: 'Dokkaebi', pic: 'Y2S4_BADGE_Dokkaebi_L.avif', atk: true },
  { name: 'Zofia', pic: 'Y2S3_BADGE_Zofia_L.png', atk: true },
  { name: 'Ela', pic: 'Y2S3_BADGE_Ela_L.avif', atk: false },
  { name: 'Ying', pic: 'Y2S2_BADGE_Ying_L.avif', atk: true },
  { name: 'Lesion', pic: 'Y2S2_BADGE_Lesion_L.avif', atk: false },
  { name: 'Mira', pic: 'Y2S1_BADGE_Mira_L.png', atk: false },
  { name: 'Jackal', pic: 'Y2S1_BADGE_Jackal_L.avif', atk: true },
  { name: 'Hibana', pic: 'Y1S4_BADGE_Hibana_L.avif', atk: true },
  { name: 'Echo', pic: 'Y1S4_BADGE_Echo_L.png', atk: false },
  { name: 'Caveira', pic: 'Y1S3_BADGE_Caveira_L.avif', atk: false },
  { name: 'Capitano', pic: 'Y1S3_BADGE_Capitao_L.png', atk: true },
  { name: 'Blackbeard', pic: 'Y1S2_BADGE_Blackbeard_L.avif', atk: true },
  { name: 'Valkyrie', pic: 'Y1S2_BADGE_Valkyrie_L.png', atk: false },
  { name: 'Buck', pic: 'Y1S1_BADGE_Buck_L.png', atk: true },
  { name: 'Frost', pic: 'Y1S1_BADGE_Frost_L.png', atk: false },
  { name: 'Mute', pic: 'Y0R6_BADGE_Mute_L.avif', atk: false },
  { name: 'Sledge', pic: 'Y0R6_BADGE_Sledge_L.png', atk: true },
  { name: 'Smoke', pic: 'Y0R6_BADGE_Smoke_L.avif', atk: false },
  { name: 'Thatcher', pic: 'r6s-operators-badge-thatcher.avif', atk: true },
  { name: 'Ash', pic: 'Y0R6_BADGE_Ash_L.png', atk: true },
  { name: 'Castle', pic: 'Y0R6_BADGE_Castle_L.avif', atk: false },
  { name: 'Pulse', pic: 'Y0R6_BADGE_Pulse_L.png', atk: false },
  { name: 'Thermite', pic: 'Y0R6_BADGE_Thermite_L.png', atk: true },
  { name: 'Montagne', pic: 'Y0R6_BADGE_Montagne_L.png', atk: true },
  { name: 'Twitch', pic: 'Y0R6_BADGE_Twitch_L.png', atk: true },
  { name: 'Doc', pic: 'Y0R6_BADGE_Doc_L.avif', atk: false },
  { name: 'Rook', pic: 'Y0R6_BADGE_Rook_L.png', atk: false },
  { name: 'Jäger', pic: 'Y0R6_BADGE_Jager_L.png', atk: false },
  { name: 'Bandit', pic: 'Y0R6_BADGE_Bandit_L.png', atk: false },
  { name: 'Blitz', pic: 'Y0R6_BADGE_Blitz_L.png', atk: true },
  { name: 'IQ', pic: 'Y0R6_BADGE_IQ_L.png', atk: true },
  { name: 'Fuze', pic: 'Y0R6_BADGE_Fuze_L.png', atk: true },
  { name: 'Glaz', pic: 'Y0R6_BADGE_Glaz_L.png', atk: true },
  { name: 'Tachanka', pic: 'Y0R6_BADGE_Tachanka_L.avif', atk: false },
  { name: 'Kapkan', pic: 'Y0R6_BADGE_Kapkan_L.png', atk: false },
]);

const selectionop = ref(true);

const filteroperators = computed(() =>
  operators.value.filter((op) => op.atk === selectionop.value),
);
const selectedmap = ref(R6Maps.value[0]);

const selectedfloor = ref(selectedmap.value.files[0]);
const selectedIcon = ref();

const icons = ref([]);

const canvas = ref(null);
const mapImg = ref(null);
const ctx = ref(null);
const isDrawing = ref(false);
const isDrawingMode = ref(false);
const canvasContent = ref(null);

function saveCanvasContent() {
  if (canvas.value) {
    canvasContent.value = canvas.value.toDataURL();
  }
}

function restoreCanvasContent() {
  if (canvas.value && canvasContent.value && ctx.value) {
    const img = new Image();
    img.onload = () => {
      ctx.value.drawImage(img, 0, 0);
    };
    img.src = canvasContent.value;
  }
}

function initCanvas() {
  if (!canvas.value || !mapImg.value) return;

  canvas.value.width = mapImg.value.naturalWidth;
  canvas.value.height = mapImg.value.naturalHeight;

  ctx.value = canvas.value.getContext('2d');
  ctx.value.lineWidth = 2;
  ctx.value.strokeStyle = 'red';

  restoreCanvasContent();
}

function getMousePos(event) {
  const rect = canvas.value.getBoundingClientRect();
  const scaleX = canvas.value.width / rect.width;
  const scaleY = canvas.value.height / rect.height;

  return {
    x: (event.clientX - rect.left) * scaleX,
    y: (event.clientY - rect.top) * scaleY,
  };
}

function startDraw(event) {
  if (!ctx.value || !isDrawingMode.value) return;
  isDrawing.value = true;
  const pos = getMousePos(event);
  ctx.value.beginPath();
  ctx.value.moveTo(pos.x, pos.y);
}

function draw(event) {
  if (!ctx.value || !isDrawing.value) return;
  const pos = getMousePos(event);
  ctx.value.lineTo(pos.x, pos.y);
  ctx.value.stroke();
}

function stopDraw() {
  if (isDrawing.value) {
    isDrawing.value = false;
    saveCanvasContent();
  }
}

function placeIcon(event) {
  if (isDrawingMode.value) return;

  const rect = event.currentTarget.getBoundingClientRect();
  const x = event.clientX - rect.left;
  const y = event.clientY - rect.top;

  icons.value.push({
    id: Date.now(),
    pic: operatorPath + selectedIcon.value,
    x,
    y,
  });
}

function clearCanvas() {
  if (ctx.value && canvas.value) {
    ctx.value.clearRect(0, 0, canvas.value.width, canvas.value.height);
    canvasContent.value = null;
    icons.value.length = 0;
  }
}

watch([selectedmap, selectedfloor], async ([newMap, newFloor], [oldMap, oldFloor]) => {
  if (oldMap && oldFloor) {
    saveCanvasContent();
  }

  await nextTick();

  if (mapImg.value && !mapImg.value.complete) {
    await new Promise((resolve) => {
      mapImg.value.onload = resolve;
    });
  }

  initCanvas();
});

onMounted(() => {
  if (mapImg.value && mapImg.value.complete) {
    initCanvas();
  }
});

function onMapImageLoad() {
  initCanvas();
}
</script>

<template>
  <Header>
    <p class="text-center fs-4">R6 Breachbook</p>
  </Header>

  <div id="test" class="container">
    <div class="row">
      <div class="col">
        <div id="MapSelection" class="dropdown d-grid gap-2">
          <button
            id="MapSelectionB"
            class="btn btn-outline-primary dropdown-toggle m-1"
            type="button"
            data-bs-toggle="dropdown"
            aria-expanded="false"
          >
            Select the Map
          </button>
          <ul class="dropdown-menu">
            <li v-for="map in R6Maps" :key="map.name">
              <a class="dropdown-item" @click="selectedmap = map" href="#">{{ map.name }}</a>
            </li>
          </ul>
        </div>
      </div>
    </div>
    <div class="row">
      <div class="col-2">
        <div class="row">
          <div class="col">
            <nav class="navbar bg-body-secondary mt-1 mx-1 rounded-top">
              <form class="container-fluid justify-content-center">
                <button id="BA" type="button" @click="selectionop = true" class="btn">
                  Attack
                </button>
                <button id="BD" type="button" @click="selectionop = false" class="btn">
                  Defence
                </button>
              </form>
            </nav>
          </div>
        </div>
        <div class="row">
          <div id="colop" class="col bg-body-secondary rounded-bottom mx-3">
            <button
              type="button"
              class="btn"
              v-for="op in filteroperators"
              :key="op.name"
              @click="
                selectedIcon = op.pic;
                isDrawingMode = false;
              "
            >
              {{ op.name }} <img :src="operatorPath + op.pic" class="imgop" alt="..." />
            </button>
          </div>
        </div>
      </div>
      <div class="col-10">
        <div class="row">
          <nav class="navbar bg-body-secondary mt-1 mx-2 rounded">
            <form class="container-fluid justify-content-start">
              <button
                v-for="floor in selectedmap.files"
                @click="selectedfloor = floor"
                :key="floor"
                type="button"
                class="btn"
              >
                {{ 'Floor ' + floor[0] }}
              </button>
              <button type="button" class="btn" @click="isDrawingMode = !isDrawingMode">
                {{ isDrawingMode ? 'Stop Drawing' : 'Start Drawing' }}
              </button>
              <button type="button" @click="clearCanvas" class="btn mx-2">Clear Canvas</button>
              Selected Operator<img
                :src="operatorPath + selectedIcon"
                class="imgop"
                alt="OP not chosen"
              />
            </form>
          </nav>
        </div>
        <div class="row">
          <div class="map-container" @click="placeIcon">
            <img
              ref="mapImg"
              :src="mappath + selectedmap.name + '/' + selectedfloor"
              class="map-img"
              @load="onMapImageLoad"
              :key="selectedmap.name + selectedfloor"
            />

            <img
              v-for="icon in icons"
              :key="icon.id"
              :src="icon.pic"
              class="icon"
              :style="{ left: icon.x + 'px', top: icon.y + 'px' }"
              @click.stop
            />

            <canvas
              ref="canvas"
              class="drawing"
              :style="{ pointerEvents: isDrawingMode ? 'auto' : 'none' }"
              @mousedown="startDraw"
              @mousemove="draw"
              @mouseup="stopDraw"
              @mouseleave="stopDraw"
            />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
#test {
  background-color: rgb(255, 255, 255);
}
.dropdown-menu {
  overflow-y: scroll;
  max-height: 15vmax;
}
#colop {
  overflow-y: scroll;
  max-height: 36vmax;
}
.imgop {
  height: 2vmax;
}
.map-img {
  width: 64vmax;
  display: block;
}
.icon {
  position: absolute;
  width: 2vmax;
  transform: translate(-50%, -50%);
  z-index: 2;
}
.map-container {
  position: relative;
}
.drawing {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 3;
  pointer-events: none;
}
</style>
