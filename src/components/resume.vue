<template>
  <section class="resume">
    <header class="resume-header">
      <h1>{{ name }}</h1>
      <p>{{ address }}</p>
      <p>
        <strong>Email:</strong> <a :href="`mailto:${email}`">{{ email }}</a> |
        <strong>Phone:</strong> {{ phone }}
      </p>
    </header>

    <section class="summary">
      <h2>Professional Summary</h2>
      <p>{{ summary }}</p>
    </section>

    <section class="skills">
      <h2>Skills</h2>
      <ul>
        <li v-for="skill in skills" :key="skill">{{ skill }}</li>
      </ul>
    </section>

    <section class="experience">
      <h2>Work Experience</h2>
      <div v-for="job in experience" :key="job.company" class="job">
        <h3>{{ job.position }} - {{ job.company }}</h3>
        <p class="job-dates">{{ job.startDate }} - {{ job.endDate }}</p>
        <ul>
          <li v-for="duty in job.duties" :key="duty">{{ duty }}</li>
        </ul>
      </div>
    </section>

    <section class="education">
      <h2>Education</h2>
      <div v-for="edu in education" :key="edu.institution" class="education-item">
        <h3>{{ edu.degree }} - {{ edu.institution }}</h3>
        <p class="edu-dates">{{ edu.startDate }} - {{ edu.endDate }}</p>
      </div>
    </section>
  </section>
</template>

<script>
export default {
  name: "Resume",
  data() {
    return {
      name: "Manaloto, Johnzelle",
      address: "123 Main St, Example, Philippines",
      email: "example@example.com",
      phone: "+1 (555) 123-4567",
      summary:
        "Experienced software developer with a strong background in building scalable web applications and working with modern JavaScript frameworks.",
      skills: [
        "JavaScript",
        "Vue.js",
        "HTML5 & CSS3",
        "Node.js",
        "REST APIs",
        "Git & Version Control",
      ],
      experience: [
        {
          position: "Frontend Developer",
          company: "Tech Solutions Inc.",
          startDate: "Jan 2020",
          endDate: "Present",
          duties: [
            "Developed and maintained web applications using Vue.js.",
            "Collaborated with designers and backend developers to create seamless user experiences.",
            "Optimized application performance and accessibility.",
          ],
        },
        {
          position: "Junior Developer",
          company: "WebWorks",
          startDate: "Jun 2018",
          endDate: "Dec 2019",
          duties: [
            "Assisted in developing client websites and internal tools.",
            "Participated in code reviews and team meetings.",
            "Maintained documentation and testing suites.",
          ],
        },
      ],
      education: [
        {
          degree: "Bachelor of Web Development in Information Technology",
          institution: "Holy Angel University",
          startDate: "2020",
          endDate: "2027",
        },
      ],
    };
  },
};
</script>

<style scoped>
.resume {
  max-width: 700px;
  margin: 2rem auto;
  font-family: Arial, sans-serif;
  color: #333;
  line-height: 1.5;
}

.resume-header {
  text-align: center;
  margin-bottom: 2rem;
}

.resume-header h1 {
  margin: 0;
  font-size: 2.5rem;
}

.resume-header p {
  margin: 0.2rem 0;
  font-size: 1rem;
}

section {
  margin-bottom: 1.5rem;
}

h2 {
  border-bottom: 2px solid #333;
  padding-bottom: 0.3rem;
  margin-bottom: 0.8rem;
  font-size: 1.5rem;
}

ul {
  list-style-type: disc;
  padding-left: 1.5rem;
}

.job, .education-item {
  margin-bottom: 1rem;
}

.job-dates, .edu-dates {
  font-style: italic;
  font-size: 0.9rem;
  color: #666;
  margin-bottom: 0.5rem;
}
</style>