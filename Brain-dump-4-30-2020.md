# Data Model

- Session
    - name
    - startsAt
    - length
    - modifiers

- User
    - email
    - gameName
    - gameUuid

- SessionUser
    - sessionId
    - userId

- SessionUserStatistic
    - sessionId
    - userId
    - statisticName
    - value

- SessionUserKill
    - sessionId
    - userId
    - victimUserId

# Statistics

- Damage Dealt
- Damage Taken
- Distance Walked
- Distance Sprinted
- Mob Kills
- Deaths
- Player kills
- Time played
- Block mined
- Cake eaten

# Sessions

### Session Lengths

- Long Term: Annual
    - 2021 Session, 2022 Session
- Medium term: Monthly
    - April 2021 Session, May 2021 Session
- Short term: Weekly
    - Week 32 2021 Session or 2021 Weekly Session #32
- Lightning: 2-4 Hours
    - 15th Lightning Session or Lightning Session #15

### Session Modifiers

- Lives - Drop a life on kill
- 2nd Chance - Everyone gets an extra life
- Hotswap - At set intervals, randomly switch positions of all players
- Always night
- World generation - Amplified / Floating Islands / Caves
- Holy - Nether is disabled
- Hell - Start in the nether
- Sugar - perma speed effect
- Out of shape - perma weakness effect
- Saturated - Never hungry
- Kitted - Start with a starter kit
- Gliders - Start with an elytra
- Afraid of the dark - Staying in the dark too long will cause damage
- Enchantless - Enchanting is disabled