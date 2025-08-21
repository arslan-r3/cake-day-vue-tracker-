# Cake Day Tracker - Vue.js Frontend

This is a Vue.js frontend application built with Tailwind CSS that helps teams keep track of developer birthdays and cake celebrations in the office.

## About This Project

We believe everyone deserves to celebrate their birthday with cake. This application was created to help teams track developer birthdays and manage cake scheduling efficiently. The frontend is built with Vue.js and styled with Tailwind CSS, working together with a Laravel backend API.

## How It Works

The application processes a simple text file containing developer information in this format:

```
[Person Name],[Date of Birth (yyyy-mm-dd)]
```

Example entries:
```
Luna,2021-09-21
Freya,2024-01-20
```

The system displays birthday information on a large office monitor, showing teams when cake days are approaching. The interface presents information in an easy-to-read format:

| Date | Small Cakes | Large Cakes | People Getting Cake |

## Cake Day Rules

The application follows these workplace cake policies:

- Small cakes are provided on an employee's first working day after their birthday
- All employees receive their birthday as a day off
- The office is closed on weekends, Christmas Day, Boxing Day, and New Year's Day
- If someone's birthday falls on a closed day, they get the next working day off
- When two or more cake days coincide, we provide one large cake to share instead
- If cake is scheduled for two consecutive days, we provide one large cake on the second day
- For health reasons, the day after each cake must be cake-free, with any postponed cakes moved to the next working day
- There is never more than one cake served per day

## Technical Implementation

This Vue.js application serves as the frontend interface that connects to a Laravel API backend. The combination provides a complete solution for managing office birthday celebrations and cake scheduling.

## Live Demo

You can see the application in action at our [live demo](https://vue.iamtechwriter.com/). This fully functional version demonstrates how the frontend communicates with the Laravel API.

## Project Structure

Key areas to explore:
- [Components Directory](https://github.com/umernaeem/vue/tree/main/src/components) - Contains all Vue components used in the application

## Contributors

- **Arslan Ilyas** - Project Contributor

## Getting Started

1. Clone this repository
2. Install dependencies with `npm install`
3. Configure your API endpoints
4. Run the development server with `npm run dev`

This application makes office birthday celebrations more organized and ensures no one misses out on their special day.
