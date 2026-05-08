<template>
  <div class="timetable">
    <h2>Weekly Timetable</h2>
    
    <!-- Day buttons -->
    <div class="days">
      <button 
        v-for="day in days" 
        :key="day" 
        @click="selectedDay = day"
        :class="{ active: selectedDay === day }"
      >
        {{ day }}
      </button>
    </div>

    <!-- Timetable for selected day -->
    <div class="schedule">
      <h3>{{ selectedDay }}'s Timetable</h3>
      <ul>
        <li v-for="(item, index) in timetable[selectedDay]" :key="index">
          {{ item.time }} - {{ item.activity }}
        </li>
      </ul>
    </div>

    <!-- Daily activities -->
    <div class="activities">
      <h3>Daily Activities</h3>
      <ul>
        <li v-for="(activity, index) in dailyActivities" :key="index">
          ✅ {{ activity }}
        </li>
      </ul>
    </div>
  </div>
</template>

<script>
export default {
  name: "Timetable",
  data() {
    return {
      days: ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"],
      selectedDay: "Monday",
      timetable: {
        Monday: [
          { time: "08:00", activity: "Math Class" },
          { time: "10:00", activity: "Science Lab" },
          { time: "14:00", activity: "Sports Practice" }
        ],
        Tuesday: [
          { time: "09:00", activity: "English Literature" },
          { time: "11:00", activity: "History Discussion" },
          { time: "15:00", activity: "Art Workshop" }
        ],
        Wednesday: [
          { time: "08:30", activity: "Computer Science" },
          { time: "12:00", activity: "Group Project" },
          { time: "16:00", activity: "Music Class" }
        ],
        Thursday: [
          { time: "09:00", activity: "Physics Lecture" },
          { time: "13:00", activity: "Chemistry Lab" },
          { time: "17:00", activity: "Debate Club" }
        ],
        Friday: [
          { time: "08:00", activity: "Geography Class" },
          { time: "11:00", activity: "Economics Seminar" },
          { time: "14:00", activity: "Basketball Training" }
        ],
        Saturday: [
          { time: "10:00", activity: "Coding Bootcamp" },
          { time: "13:00", activity: "Photography Workshop" },
          { time: "18:00", activity: "Movie Night" }
        ],
        Sunday: [
          { time: "09:00", activity: "Yoga Session" },
          { time: "12:00", activity: "Family Brunch" },
          { time: "15:00", activity: "Reading Club" }
        ]
      },
      dailyActivities: [
        "Morning Exercise",
        "Read for 30 minutes",
        "Complete homework",
        "Prepare for next day"
      ]
    };
  }
};
</script>

<style>
.timetable {
  font-family: Arial, sans-serif;
  max-width: 600px;
  margin: auto;
}
.days button {
  margin: 5px;
  padding: 10px;
  cursor: pointer;
}
.days .active {
  background-color: #42b983;
  color: white;
}
.schedule, .activities {
  margin-top: 20px;
}
</style>
