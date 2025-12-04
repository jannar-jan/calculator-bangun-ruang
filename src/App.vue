<script setup lang="ts">
import { ref, computed } from 'vue'; 

// Definisikan tipe untuk data input
interface InputValues {
    side: number;
    radius: number;
    height: number;
}

// 1. DATA REAKTIF (Model)
const availableShapes = ref([
  { id: 'cube', name: 'Kubus' },
  { id: 'sphere', name: 'Bola' },
  { id: 'cylinder', name: 'Tabung' }
]);

const selectedShapeId = ref('cube');
const inputValues = ref<InputValues>({
    side: 0, 
    radius: 0, 
    height: 0,
});

// 2. COMPUTED PROPERTY (Logika Perhitungan)
const pi = Math.PI;

const calculationResult = computed(() => {
  const shape = selectedShapeId.value;
  const { side, radius, height } = inputValues.value;
  
  // Periksa input negatif atau tidak valid
  if (side < 0 || radius < 0 || height < 0 || isNaN(side) || isNaN(radius) || isNaN(height)) {
      return { volume: 'Input tidak valid', area: 'Input tidak valid' };
  }
  
  // Jika semua input adalah 0, kembalikan 0.00
  if (shape === 'cube' && side === 0) return { volume: '0.00', area: '0.00' };
  if (shape === 'sphere' && radius === 0) return { volume: '0.00', area: '0.00' };
  if (shape === 'cylinder' && (radius === 0 || height === 0)) return { volume: '0.00', area: '0.00' };


  let volume = 0;
  let area = 0;

  switch (shape) {
    case 'cube':
      // Volume: s³ | Luas Permukaan: 6s²
      volume = side * side * side;
      area = 6 * side * side;
      break;

    case 'sphere':
      // Volume: (4/3)πr³ | Luas Permukaan: 4πr²
      volume = (4 / 3) * pi * radius ** 3;
      area = 4 * pi * radius ** 2;
      break;

    case 'cylinder':
      // Volume: πr²t | Luas Permukaan: 2πr(r + t)
      volume = pi * radius ** 2 * height;
      area = 2 * pi * radius * (radius + height);
      break;
      
    default:
      return { volume: 'N/A', area: 'N/A' };
  }

  // Bulatkan hasil ke 2 desimal
  return {
    volume: volume.toFixed(2),
    area: area.toFixed(2)
  };
});
</script>

<template>
  <div id="app-layout">
    
    <aside class="sidebar">
      <h3>Menu Aplikasi</h3>
      <ul>
        <li><a href="#">Beranda</a></li>
        <li><a href="#">Tentang Kalkulator</a></li>
        <li><a href="#">Pengaturan</a></li>
      </ul>
      
      <div class="shape-selector">
        <h4>Pilih Bangun Ruang:</h4>
        <select id="shape" v-model="selectedShapeId">
          <option 
            v-for="shape in availableShapes" 
            :key="shape.id" 
            :value="shape.id"
          >
            {{ shape.name }}
          </option>
        </select>
      </div>
    </aside>

    <main class="main-content">
      
      <div class="calculator-container">
        <h1>Kalkulator Bangun Ruang</h1>
        
        <div class="input-area">
          <hr>
          
          <div v-if="selectedShapeId === 'cube'">
            <h3>Kubus</h3>
            <label for="side">Panjang Sisi (s):</label>
            <input 
              id="side" 
              type="number" 
              v-model.number="inputValues.side"
              min="0"
            >
          </div>

          <div v-else-if="selectedShapeId === 'sphere'">
            <h3>Bola</h3>
            <label for="radius">Jari-Jari (r):</label>
            <input 
              id="radius-sph" 
              type="number" 
              v-model.number="inputValues.radius"
              min="0"
            >
          </div>
          
          <div v-else-if="selectedShapeId === 'cylinder'">
            <h3>Tabung</h3>
            <div>
              <label for="radius">Jari-Jari (r):</label>
              <input 
                id="radius-cyl" 
                type="number" 
                v-model.number="inputValues.radius"
                min="0"
              >
            </div>
            <div>
              <label for="height">Tinggi (t):</label>
              <input 
                id="height" 
                type="number" 
                v-model.number="inputValues.height"
                min="0"
              >
            </div>
          </div> 
        </div>

        <div class="result-area">
          <hr>
          <h2>Hasil Perhitungan</h2>
          
          <p>
            Volume: {{ calculationResult.volume }} satuan kubik
          </p>
          <p>
            Luas Permukaan: {{ calculationResult.area }} satuan persegi
          </p>
        </div>
      </div>
    </main>
  </div>
</template>

<style scoped>
/* CATATAN: Ada konflik style pada .calculator-container di input Anda.
   Saya menggabungkan dan memperbaiki style agar layout sidebar berfungsi.
*/

/* ------------------------------------------- */
/* 1. LAYOUT UTAMA (DESKTOP)                   */
/* ------------------------------------------- */

#app-layout {
  display: flex; 
  min-height: 100vh;
}

/* Gaya Sidebar */
.sidebar {
  width: 250px; 
  background-color: #34495e; 
  color: white;
  padding: 20px;
  box-shadow: 2px 0 5px rgba(0, 0, 0, 0.1);
  flex-shrink: 0;
}

.sidebar ul {
    list-style: none;
    padding: 0;
}

.sidebar li a {
    color: white;
    text-decoration: none;
    display: block;
    padding: 8px 0;
}

.sidebar .shape-selector {
    padding: 10px 0;
}
.sidebar select {
    width: 100%;
    padding: 5px;
}

/* Gaya Konten Utama */
.main-content {
  flex-grow: 1; 
  padding: 20px;
  background-color: #f4f6f9;
  overflow-y: auto; 
}

/* ------------------------------------------- */
/* 2. CONTAINER KALKULATOR (UMUM)              */
/* ------------------------------------------- */

.calculator-container {
  /* Menggabungkan dan memperbaiki style yang konflik */
  max-width: 800px; 
  margin: 0 auto; 
  padding: 30px;
  border: 1px solid #ccc; /* Border default */
  border-radius: 8px;
  background-color: white; /* Latar belakang konten */
  color: #000000;
  font-family: Arial, sans-serif;
  box-shadow: 0 4px 8px rgba(0,0,0,0.1);
}

.input-area div {
    margin-bottom: 10px;
}

.input-area label {
    display: block;
    font-weight: bold;
    margin-bottom: 5px;
}

.input-area input {
    width: 100%;
    padding: 8px;
    box-sizing: border-box;
    border: 1px solid #ccc;
    border-radius: 4px;
}

.input-area, .result-area {
  margin-bottom: 20px;
  padding: 15px;
  border: 1px solid #eee;
  border-radius: 4px;
}

/* ------------------------------------------- */
/* 3. RESPONSIVE (MOBILE)                      */
/* ------------------------------------------- */

@media (max-width: 768px) {
  #app-layout {
    flex-direction: column; /* Tumpuk sidebar di atas konten */
  }

  .sidebar {
    width: 100%; 
    height: auto;
    /* Atur tampilan sidebar agar lebih horizontal di HP */
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
  }
  
  .sidebar h3, .sidebar ul {
      width: 100%; 
      margin-bottom: 10px;
  }

  .sidebar .shape-selector {
    width: 100%; 
    padding-top: 10px;
    border-top: 1px solid rgba(255, 255, 255, 0.2);
  }

  .main-content {
    padding: 10px; 
  }

  .calculator-container {
    padding: 15px; 
    margin: 10px auto;
  }
}
</style>