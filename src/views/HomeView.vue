<template>
  <div
    class="font-sans bg-gradient-to-br from-indigo-500 to-purple-500 min-h-screen flex items-center justify-center p-4 sm:p-5"
  >
    <div class="flex flex-col h-full w-full justify-center items-center">
      <div
        class="bg-white/95 rounded-3xl p-6 sm:p-8 shadow-2xl max-w-lg w-full text-center backdrop-backdrop-blur-md border-2 border-white/30"
      >
        <h1
          class="text-3xl sm:text-4xl text-pink-500 mb-2 font-bold drop-shadow-md animate-bounce-custom"
        >
          🎵 Music Stopper
        </h1>
        <p class="text-purple-600 text-base sm:text-lg mb-6">
          Play the music and let it stop randomly.
        </p>

        <!-- Song Selection Section -->
        <div
          class="mb-4 p-4 rounded-2xl bg-gray-100 flex flex-col items-center justify-center gap-3"
        >
          <select
            v-model="selectedWebSong"
            @change="loadWebSong"
            class="w-full p-3 rounded-lg border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-500 text-gray-700"
          >
            <option value="" disabled selected>Select a Song from Web</option>
            <option v-for="song in webSongs" :value="song.url">
              {{ song.name }}
            </option>
          </select>
          <span class="text-gray-500 font-semibold text-sm">or</span>
          <label
            for="fileInput"
            class="w-full inline-block bg-gradient-to-br from-orange-500 to-orange-600 text-white font-semibold py-3 px-4 rounded-full text-base cursor-pointer transition-all duration-300 shadow-lg hover:shadow-xl hover:transform hover:-translate-y-1 text-center"
          >
            📂 Upload Song
          </label>
          <input
            type="file"
            ref="fileInput"
            @change="uploadFile"
            accept="audio/*"
            id="fileInput"
            class="hidden"
          />
        </div>

        <!-- Song Info -->
        <div
          v-if="currentSong"
          class="mb-4 p-3 bg-gradient-to-br from-green-100 to-green-200 rounded-2xl border-l-4 border-green-500 animate-fadeIn"
        >
          <div class="text-lg text-green-800 font-bold">{{ currentSong }}</div>
        </div>

        <!-- Controls -->
        <div class="flex flex-wrap justify-center gap-3 mb-6">
          <button
            @click="startMusic"
            :disabled="!audioFile || isPlaying"
            class="control-btn bg-gradient-to-br from-green-500 to-green-600 text-white font-bold py-2 px-4 rounded-full text-base cursor-pointer transition-all duration-300 shadow-md hover:shadow-lg hover:transform hover:-translate-y-1 disabled:opacity-50 disabled:cursor-not-allowed disabled:transform-none disabled:shadow-none"
          >
            ▶️ Start
          </button>
          <button
            @click="continueMusic"
            :disabled="!audioFile || !isPaused"
            class="control-btn bg-gradient-to-br from-blue-500 to-blue-600 text-white font-bold py-2 px-4 rounded-full text-base cursor-pointer transition-all duration-300 shadow-md hover:shadow-lg hover:transform hover:-translate-y-1 disabled:opacity-50 disabled:cursor-not-allowed disabled:transform-none disabled:shadow-none"
          >
            ⏯ Resume
          </button>
          <button
            @click="restartMusic"
            :disabled="!audioFile"
            class="control-btn bg-gradient-to-br from-yellow-500 to-yellow-600 text-white font-bold py-2 px-4 rounded-full text-base cursor-pointer transition-all duration-300 shadow-md hover:shadow-lg hover:transform hover:-translate-y-1 disabled:opacity-50 disabled:cursor-not-allowed disabled:transform-none disabled:shadow-none"
          >
            🔄 Restart
          </button>
          <button
            @click="pauseMusic"
            :disabled="!audioFile || (!isPlaying && !isPaused)"
            class="control-btn bg-gradient-to-br from-red-500 to-red-600 text-white font-bold py-2 px-4 rounded-full text-base cursor-pointer transition-all duration-300 shadow-md hover:shadow-lg hover:transform hover:-translate-y-1 disabled:opacity-50 disabled:cursor-not-allowed disabled:transform-none disabled:shadow-none"
          >
            ⏹ Stop
          </button>
          <button
            @click="showSettings"
            class="control-btn bg-gradient-to-br from-purple-500 to-purple-600 text-white font-bold py-2 px-4 rounded-full text-base cursor-pointer transition-all duration-300 shadow-md hover:shadow-lg hover:transform hover:-translate-y-1"
          >
            ⚙️ Settings
          </button>
        </div>

        <!-- Status -->
        <div
          class="status p-3 rounded-2xl font-bold text-base min-h-12 flex items-center justify-center animate-fadeIn"
          :class="statusClass"
        >
          {{ statusMessage }}
        </div>

        <!-- Time Display -->
        <div
          v-if="audioFile"
          class="mt-4 p-3 bg-gradient-to-br from-blue-100 to-blue-200 rounded-xl text-blue-800 font-bold"
        >
          ⏱ Random Stop: {{ minDuration }}s - {{ maxDuration }}s
        </div>

        <!-- Audio Element -->
        <audio ref="audioPlayer" @ended="onAudioEnded" @timeupdate="onTimeUpdate"></audio>
      </div>
    </div>

    <!-- Settings Modal (Custom Modal) -->
    <div
      v-if="showModal"
      class="fixed inset-0 bg-slate-900/75 flex items-center backdrop-blur-md justify-center z-50 animate-fadeIn"
      @click.self="closeModal"
    >
      <div
        class="bg-white rounded-3xl p-8 max-w-sm w-11/12 text-center shadow-2xl animate-slideIn border-4 border-purple-400 transform transition-all duration-500 ease-in-out hover:scale-105"
      >
        <h2 class="text-3xl text-purple-600 font-extrabold mb-4 drop-shadow-sm">⚙️ Settings</h2>

        <div class="text-left mb-4">
          <label class="block text-gray-700 font-bold mb-1">⏱ Minimum Duration (seconds):</label>
          <input
            type="number"
            v-model.number="tempMinDuration"
            min="1"
            max="300"
            class="w-full p-3 border-2 border-gray-300 rounded-xl text-base focus:outline-none focus:border-purple-500 transition-colors"
          />
        </div>

        <div class="text-left mb-6">
          <label class="block text-gray-700 font-bold mb-1">⏱ Maximum Duration (seconds):</label>
          <input
            type="number"
            v-model.number="tempMaxDuration"
            min="1"
            max="300"
            class="w-full p-3 border-2 border-gray-300 rounded-xl text-base focus:outline-none focus:border-purple-500 transition-colors"
          />
        </div>

        <div class="flex justify-center gap-3">
          <button
            @click="saveSettings"
            class="bg-gradient-to-br from-green-500 to-green-600 text-white font-bold py-3 px-6 rounded-full transition-all duration-300 hover:transform hover:-translate-y-1 shadow-md hover:shadow-lg"
          >
            💾 Save
          </button>
          <button
            @click="closeModal"
            class="bg-gradient-to-br from-gray-500 to-gray-600 text-white font-bold py-3 px-6 rounded-full transition-all duration-300 hover:transform hover:-translate-y-1 shadow-md hover:shadow-lg"
          >
            ❌ Cancel
          </button>
        </div>
      </div>
    </div>

    <!-- Custom Alert Modal (More Attractive) -->
    <div
      v-if="showCustomAlert"
      class="fixed inset-0 bg-slate-900/75 backdrop-blur-md flex items-center justify-center z-50 animate-fadeIn"
      @click.self="showCustomAlert = false"
    >
      <div
        class="bg-white rounded-3xl p-8 max-w-sm w-11/12 text-center shadow-2xl animate-slideIn border-4 border-red-400 transform transition-all duration-500 ease-in-out hover:scale-105"
      >
        <h2 class="text-3xl text-red-500 font-extrabold mb-3 drop-shadow-sm">⚠️ Warning</h2>
        <p class="mb-6 text-gray-700 text-lg">{{ customAlertMessage }}</p>
        <button
          @click="showCustomAlert = false"
          class="bg-red-500 text-white font-bold py-3 px-6 rounded-full transition-all duration-300 hover:bg-red-600 shadow-md hover:shadow-lg"
        >
          Close
        </button>
      </div>
    </div>

    <!-- Dynamic Decision Modal (Replaces SweetAlert) -->
    <div
      v-if="showDecisionModal"
      class="fixed inset-0 bg-slate-900/75 backdrop-blur-md flex items-center justify-center z-50 animate-fadeIn"
      @click.self="showDecisionModal = false"
    >
      <div
        class="bg-white rounded-3xl p-8 max-w-sm w-11/12 text-center shadow-2xl animate-slideIn border-4 border-purple-400 transform transition-all duration-500 ease-in-out hover:scale-105"
      >
        <h2 class="text-3xl text-purple-600 font-extrabold mb-3 drop-shadow-sm">
          🎵 Music Stopped!
        </h2>
        <p class="mb-6 text-gray-700 text-lg">Please select your action.</p>

        <div class="flex justify-center gap-4 mt-6">
          <button
            @click="handleDecision('continue')"
            class="bg-gradient-to-br from-blue-500 to-blue-600 text-white font-bold py-3 px-6 rounded-full transition-all duration-300 hover:transform hover:-translate-y-1 shadow-md hover:shadow-lg"
          >
            ▶️ Resume
          </button>
          <button
            @click="handleDecision('stop')"
            class="bg-gradient-to-br from-gray-500 to-gray-600 text-white font-bold py-3 px-6 rounded-full transition-all duration-300 hover:transform hover:-translate-y-1 shadow-md hover:shadow-lg"
          >
            ⏹ Stop
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onBeforeUnmount } from "vue";

const audioFile = ref(null);
const currentSong = ref("");
const isPlaying = ref(false);
const isPaused = ref(false);
const minDuration = ref(10);
const maxDuration = ref(30);
const tempMinDuration = ref(10);
const tempMaxDuration = ref(30);
const showModal = ref(false);
const showCustomAlert = ref(false);
const customAlertMessage = ref("");
const showDecisionModal = ref(false);
const selectedWebSong = ref("");
const audioPlayer = ref(null);

let randomStopTimeout = null;
let nextStopTime = null;

const webSongs = ref([
  {
    name: "🎵 Gaming Minecraft - TataMusic",
    url: "https://cdn.pixabay.com/download/audio/2025/07/20/audio_2ddcd43e0d.mp3?filename=game-gaming-minecraft-background-music-377647.mp3",
  },
  {
    name: "🎵 Comedy Song",
    url: "https://cdn.pixabay.com/download/audio/2025/05/25/audio_ad82222d79.mp3?filename=comedy-funny-cartoon-background-music-346752.mp3",
  },
  {
    name: "🎵 Kids Gaming - HitsLab",
    url: "https://cdn.pixabay.com/download/audio/2025/01/31/audio_210b378eb7.mp3?filename=kids-game-gaming-background-music-295075.mp3",
  },
  {
    name: "🎵 Twinkle Twinkle Little Star",
    url: "https://www.learningcontainer.com/wp-content/uploads/2020/02/Kalimba.mp3",
  },
  {
    name: "🎵 Old MacDonald Had a Farm",
    url: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3",
  },
]);

const statusClass = computed(() => {
  if (isPlaying.value)
    return "bg-gradient-to-r from-green-300 to-green-400 text-green-800 animate-pulse-custom";
  if (isPaused.value) return "bg-gradient-to-r from-yellow-200 to-yellow-300 text-yellow-800";
  return "bg-gradient-to-r from-red-200 to-red-300 text-red-800";
});

const statusMessage = computed(() => {
  if (isPlaying.value) return "🎵 Playing music... Get ready for a random stop!";
  if (isPaused.value) return "⏸ Music is paused. Press Resume to continue!";
  if (audioFile.value) return "⏹ Music stopped. Press Start to begin!";
  return "📁 Please select or upload a song first!";
});

const showCustomAlertModal = (message) => {
  customAlertMessage.value = message;
  showCustomAlert.value = true;
};

const handleDecision = (action) => {
  showDecisionModal.value = false;
  if (action === "continue") {
    continueMusic();
  } else if (action === "stop") {
    stopAndReset();
  }
};

const stopAndReset = () => {
  if (audioFile.value) {
    audioPlayer.value.pause();
    audioPlayer.value.currentTime = 0;
  }
  isPlaying.value = false;
  isPaused.value = false;
  clearRandomStop();
};

const pauseMusic = () => {
  if (audioFile.value && isPlaying.value) {
    audioPlayer.value.pause();
    isPlaying.value = false;
    isPaused.value = true;
    clearRandomStop();
    showDecisionModal.value = true;
  }
};

const loadWebSong = () => {
  if (selectedWebSong.value) {
    stopAndReset();
    const song = webSongs.value.find((s) => s.url === selectedWebSong.value);
    currentSong.value = song.name;
    audioPlayer.value.src = selectedWebSong.value;
    audioFile.value = selectedWebSong.value;
  }
};

const uploadFile = (event) => {
  const file = event.target.files[0];
  if (file && file.type.startsWith("audio/")) {
    stopAndReset();
    if (audioFile.value && audioFile.value.startsWith("blob:")) {
      URL.revokeObjectURL(audioFile.value);
    }
    audioFile.value = URL.createObjectURL(file);
    currentSong.value = file.name.replace(/\.[^/.]+$/, "");
    audioPlayer.value.src = audioFile.value;
    selectedWebSong.value = "";
  } else {
    showCustomAlertModal("⚠️ Please select a valid audio file!");
  }
};

const startMusic = () => {
  if (audioFile.value) {
    if (isPaused.value) {
      continueMusic();
      return;
    }
    audioPlayer.value.currentTime = 0;
    audioPlayer.value.play();
    isPlaying.value = true;
    isPaused.value = false;
    setRandomStop();
  }
};

const continueMusic = () => {
  if (audioFile.value && isPaused.value) {
    audioPlayer.value.play();
    isPlaying.value = true;
    isPaused.value = false;
    setRandomStop();
  }
};

const restartMusic = () => {
  stopAndReset();
  setTimeout(() => {
    startMusic();
  }, 50);
};

const setRandomStop = () => {
  clearRandomStop();
  const randomTime = Math.random() * (maxDuration.value - minDuration.value) + minDuration.value;
  nextStopTime = Math.round(randomTime);

  randomStopTimeout = setTimeout(() => {
    if (isPlaying.value) {
      audioPlayer.value.pause();
      isPlaying.value = false;
      isPaused.value = true;
      nextStopTime = null;
      showDecisionModal.value = true;
    }
  }, randomTime * 1000);
};

const clearRandomStop = () => {
  if (randomStopTimeout) {
    clearTimeout(randomStopTimeout);
    randomStopTimeout = null;
    nextStopTime = null;
  }
};

const showSettings = () => {
  tempMinDuration.value = minDuration.value;
  tempMaxDuration.value = maxDuration.value;
  showModal.value = true;
};

const saveSettings = () => {
  if (
    tempMinDuration.value >= 1 &&
    tempMaxDuration.value >= 1 &&
    tempMinDuration.value <= tempMaxDuration.value
  ) {
    minDuration.value = parseInt(tempMinDuration.value);
    maxDuration.value = parseInt(tempMaxDuration.value);
    showModal.value = false;
  } else {
    showCustomAlertModal("⚠️ Please enter a valid duration! (Min ≤ Max)");
  }
};

const closeModal = () => {
  showModal.value = false;
};

const onAudioEnded = () => {
  isPlaying.value = false;
  isPaused.value = false;
  clearRandomStop();
};

const onTimeUpdate = () => {
  if (isPlaying.value && nextStopTime !== null) {
    // Logic for time update is not used for any visible element, but kept for future use.
  }
};

onBeforeUnmount(() => {
  clearRandomStop();
  if (audioFile.value && audioFile.value.startsWith("blob:")) {
    URL.revokeObjectURL(audioFile.value);
  }
});
</script>

<style scoped>
/* Custom animations not available in Tailwind */
@keyframes bounce-custom {
  0%,
  20%,
  50%,
  80%,
  100% {
    transform: translateY(0);
  }
  40% {
    transform: translateY(-10px);
  }
  60% {
    transform: translateY(-5px);
  }
}

@keyframes pulse-custom {
  0%,
  100% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.05);
  }
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

@keyframes slideIn {
  from {
    transform: translateY(-50px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

.animate-bounce-custom {
  animation: bounce-custom 2s infinite;
}
.animate-pulse-custom {
  animation: pulse-custom 1.5s infinite;
}
.animate-fadeIn {
  animation: fadeIn 0.3s ease-out;
}
.animate-slideIn {
  animation: slideIn 0.3s ease-out;
}
</style>
