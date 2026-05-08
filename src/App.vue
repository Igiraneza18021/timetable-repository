<template>
  <div class="app-container">
    <div class="timetable-box">
      <div class="header-section">
        <h1>L3 SOD A TIMETABLE</h1>
        <p>Department of Software Development | Instructor: Patrick O</p>
      </div>

      <div class="table-scroll">
        <table class="modern-table">
          <thead>
            <tr>
              <th>Time/Period</th>
              <th v-for="day in days" :key="day">{{ day }}</th>
            </tr>
          </thead>
          <tbody>
            <template v-for="(row, idx) in schedule" :key="idx">
              <tr v-if="row.isBreak" class="break-row">
                <td :colspan="days.length + 1">{{ row.label }}</td>
              </tr>

              <tr v-else class="study-row">
                <td class="period-num">Period {{ row.periodNumber }}</td>
                <td v-for="day in days" :key="day">
                  <div class="cell-wrapper">
                    <input type="text" placeholder="Course..." class="course-input" />
                    <select class="activity-select">
                      <option value="">- Activity -</option>
                      <option>Lab Session</option>
                      <option>Theory</option>
                      <option>Assessment</option>
                      <option>Revision</option>
                    </select>
                  </div>
                </td>
              </tr>
            </template>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<script setup>
const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday'];

// Structure: 3 Morning -> Break -> 2 Mid -> Lunch -> 3 Afternoon -> Break -> 2 Evening
const schedule = [
  { isBreak: false, periodNumber: 1 },
  { isBreak: false, periodNumber: 2 },
  { isBreak: false, periodNumber: 3 },
  { isBreak: true, label: '☕ MORNING BREAK' },
  { isBreak: false, periodNumber: 4 },
  { isBreak: false, periodNumber: 5 },
  { isBreak: true, label: '🍴 LUNCH BREAK' },
  { isBreak: false, periodNumber: 6 },
  { isBreak: false, periodNumber: 7 },
  { isBreak: false, periodNumber: 8 },
  { isBreak: true, label: '⚡ AFTERNOON BREAK' },
  { isBreak: false, periodNumber: 9 },
  { isBreak: false, periodNumber: 10 },
];
</script>

<style scoped>
.app-container {
  min-height: 100vh;
  background-color: #f4f7f6;
  padding: 2rem;
  font-family: Arial, sans-serif;
}
.timetable-box {
  max-width: 1200px;
  margin: 0 auto;
  background: #ffffff;
  border-radius: 8px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
  overflow: hidden;
}
.header-section {
  background: #2c3e50;
  color: #ecf0f1;
  padding: 1.5rem;
  text-align: center;
}
.header-section h1 { margin: 0; font-size: 1.5rem; }
.header-section p { margin-top: 0.5rem; font-size: 0.9rem; opacity: 0.8; }
.table-scroll { overflow-x: auto; }
.modern-table { width: 100%; border-collapse: collapse; }
.modern-table th { background: #f8f9fa; padding: 1rem; text-align: left; border-bottom: 2px solid #dee2e6; color: #495057; font-size: 0.8rem; text-transform: uppercase; }
.modern-table td { padding: 0.75rem; border-bottom: 1px solid #dee2e6; vertical-align: top; }
.period-num { background: #fdfdfd; font-weight: bold; color: #3498db; width: 100px; }
.break-row { background: #fffceb; text-align: center; color: #d35400; font-size: 0.75rem; font-weight: bold; letter-spacing: 2px; }
.cell-wrapper { display: flex; flex-direction: column; gap: 4px; }
.course-input { border: none; font-size: 0.9rem; padding: 2px; outline: none; border-bottom: 1px solid transparent; }
.course-input:focus { border-bottom-color: #3498db; }
.activity-select { border: none; font-size: 0.7rem; color: #7f8c8d; cursor: pointer; background: transparent; }
.activity-select:hover { color: #2c3e50; }
</style>