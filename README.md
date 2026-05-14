import { useState, useEffect, useRef } from "react";

const theme = {
 bg: "#faf8f5",
 surface: "#ffffff",
 card: "#ffffff",
 border: "#e8e2db",
 accent: "#b5836a",
 green: "#7a9e87",
 coral: "#c0614a",
 purple: "#8f8aa0",
 yellow: "#c9a96e",
 blue: "#7a96a8",
 orange: "#b5836a",
 teal: "#6a9e96",
 text: "#1a1a1a",
 muted: "#8a8480",
};

// Family member colors -- mom + up to 6 kids
const MEMBER_COLORS = [
  "#b5836a", // Mama -- terracotta (warm orange-brown)
  "#4a90d9", // Kid 1 -- clear blue
  "#e8734a", // Kid 2 -- bold orange
  "#7b5ea7", // Kid 3 -- purple
  "#2fa87e", // Kid 4 -- emerald green
  "#d4548a", // Kid 5 -- pink-rose
  "#e0a030", // Kid 6 -- amber gold
];

const EVENT_TYPES = ["Doctor/Medical","Dentist","Therapy","Sports/Activity","School","Playdate","Vaccination","Lab/Test","Other"];

const initialKids = [
 { id: 1, name: "Aria", age: 4, dob: "2020-03-15", avatar: "", bloodType: "A+" },
 { id: 2, name: "Mason", age: 9, dob: "2015-07-22", avatar: "", bloodType: "O+" },
 { id: 3, name: "Lily", age: 0, dob: "2025-12-15", avatar: "", bloodType: "B+" },
];

const initialEvents = [
 { id: 1, memberId: "mom", date: "2026-05-20", time: "10:30", title: "6-week postpartum checkup", type: "Doctor/Medical", notes: "Bring baby", location: "Dr. Rivera" },
 { id: 2, memberId: 1, date: "2026-05-15", time: "09:00", title: "Pediatrician checkup", type: "Doctor/Medical", notes: "", location: "Dr. Patel" },
 { id: 3, memberId: 2, date: "2026-05-18", time: "15:00", title: "Soccer practice", type: "Sports/Activity",notes: "Bring water bottle", location: "City Park" },
 { id: 4, memberId: 1, date: "2026-05-22", time: "10:00", title: "Preschool show & tell", type: "School", notes: "Bring favorite toy", location: "Sunshine Preschool" },
 { id: 5, memberId: 2, date: "2026-05-10", time: "08:30", title: "Dentist appointment", type: "Dentist", notes: "", location: "Smile Dental" },
 { id: 6, memberId: "mom", date: "2026-05-10", time: "14:00", title: "Mental health follow-up", type: "Therapy", notes: "", location: "Dr. Kim" },
];

// Full CDC "Learn the Signs. Act Early." milestone checklist (2022 update)
// Organized by age group with 4 developmental domains per age
const milestoneData = {
  "2 Months": {
    "ðŸ’› Social & Emotional":    ["Calms down when spoken to or picked up","Looks at your face","Seems happy to see you when you walk up to them","Smiles when you talk to or smile at them"],
    "ðŸ—£ï¸ Language & Communication":["Makes sounds other than crying","Reacts to loud sounds"],
    "ðŸ§  Cognitive":             ["Watches you as you move","Looks at a toy for several seconds"],
    "ðŸƒ Physical & Movement":   ["Holds head up when on tummy","Moves both arms and legs","Opens hands briefly"],
  },
  "4 Months": {
    "ðŸ’› Social & Emotional":    ["Smiles on their own to get your attention","Chuckles (not yet a full laugh) when you make funny faces or sounds","Looks at you, moves, or makes sounds to get or keep your attention"],
    "ðŸ—£ï¸ Language & Communication":["Makes sounds like 'oooh' and 'aah'","Makes sounds back when you talk to them","Turns head toward the sound of your voice"],
    "ðŸ§  Cognitive":             ["If hungry, shows you they know feeding time is near by acting excited when they see the breast or bottle","Looks at their hands with interest"],
    "ðŸƒ Physical & Movement":   ["Holds head steady without support when you are holding them","Holds a toy when you put it in their hand","Uses their arm to swing at toys","Brings hands to mouth","Pushes up on elbows/forearms when on tummy"],
  },
  "6 Months": {
    "ðŸ’› Social & Emotional":    ["Knows familiar people","Likes to look at themselves in a mirror","Laughs"],
    "ðŸ—£ï¸ Language & Communication":["Takes turns making sounds with you","Blows raspberries (sticks tongue out and blows)","Makes squealing noises"],
    "ðŸ§  Cognitive":             ["Puts things in their mouth to explore them","Reaches to grab a toy they want","Closes lips to show they don't want more food"],
    "ðŸƒ Physical & Movement":   ["Rolls from tummy to back","Pushes up with straight arms when on tummy","Leans on hands to support themselves when sitting"],
  },
  "9 Months": {
    "ðŸ’› Social & Emotional":    ["Is shy, clingy, or fearful around strangers","Shows several facial expressions like happy, sad, angry, and surprised","Looks when you call their name","Reacts when you leave (looks, reaches for you, or cries)","Smiles or laughs when you play peek-a-boo"],
    "ðŸ—£ï¸ Language & Communication":["Makes a lot of different sounds like 'mamamama' and 'babababa'","Lifts arms up to be picked up"],
    "ðŸ§  Cognitive":             ["Looks for objects when dropped out of sight","Bangs two things together"],
    "ðŸƒ Physical & Movement":   ["Gets to a sitting position by themselves","Moves things from one hand to the other","Uses fingers to rake food toward themselves","Sits without support"],
  },
  "12 Months": {
    "ðŸ’› Social & Emotional":    ["Plays games with you like pat-a-cake","Waves bye-bye"],
    "ðŸ—£ï¸ Language & Communication":["Calls a parent 'mama' or 'dada' or another special name","Understands 'no' (pauses briefly or stops when you say it)"],
    "ðŸ§  Cognitive":             ["Puts something into a container, like a block in a cup","Looks for things they see you hide, like a toy under a blanket"],
    "ðŸƒ Physical & Movement":   ["Pulls up to stand","Walks, holding on to furniture","Drinks from a cup without a lid, as you hold it","Picks up things between their thumb and pointer finger"],
  },
  "15 Months": {
    "ðŸ’› Social & Emotional":    ["Copies other children while playing, like taking toys out of a container when another child does","Shows you an object they like","Claps when excited","Hugs stuffed doll or other toy","Shows you affection (hugs, cuddles, or kisses you)"],
    "ðŸ—£ï¸ Language & Communication":["Tries to say one or two words besides 'mama' or 'dada'","Looks at a familiar object when you name it","Follows directions given with both a gesture and words"],
    "ðŸ§  Cognitive":             ["Tries to use things the right way, like a phone, cup, or book","Stacks two small objects, like blocks"],
    "ðŸƒ Physical & Movement":   ["Takes a few steps on their own","Uses fingers to feed themselves some food"],
  },
  "18 Months": {
    "ðŸ’› Social & Emotional":    ["Moves away from you, but looks to make sure you are close by","Points to show you something interesting","Puts hands out for you to wash them","Looks at a few pages in a book with you","Helps you dress them by pushing arm through sleeve or lifting foot"],
    "ðŸ—£ï¸ Language & Communication":["Tries to say three or more words besides 'mama' or 'dada'","Follows one-step directions without gestures, like 'give it to me'"],
    "ðŸ§  Cognitive":             ["Copies you doing chores, like sweeping with a broom","Plays with toys in a simple way, like pushing a toy car"],
    "ðŸƒ Physical & Movement":   ["Walks without holding on to anyone or anything","Scribbles","Drinks from a cup without a lid -- may spill sometimes","Feeds themselves with fingers","Tries to use a spoon","Climbs on and off a couch or chair without help"],
  },
  "2 Years": {
    "ðŸ’› Social & Emotional":    ["Notices when others are hurt or upset, like pausing or looking sad when someone is crying","Looks at your face to see how to react in a new situation"],
    "ðŸ—£ï¸ Language & Communication":["Points to things in a book when you ask, like 'where is the bear?'","Says at least two words together, like 'more milk'","Points to at least two body parts when asked","Uses more gestures than just waving and pointing, like blowing a kiss or nodding yes"],
    "ðŸ§  Cognitive":             ["Holds something in one hand while using the other hand","Tries to use switches, knobs, or buttons on a toy","Plays with more than one toy at the same time"],
    "ðŸƒ Physical & Movement":   ["Kicks a ball","Runs","Walks (not climbs) up a few stairs with or without help","Eats with a spoon"],
  },
  "30 Months": {
    "ðŸ’› Social & Emotional":    ["Plays next to other children and sometimes plays with them","Shows you what they can do by saying 'look at me!'","Follows simple routines when told, like helping pick up toys when you say 'it's clean-up time'"],
    "ðŸ—£ï¸ Language & Communication":["Says about 50 words","Says two or more words together with one action word, like 'doggie run'","Names things in a book when you point and ask 'what is this?'","Says words like 'I', 'me', or 'we'"],
    "ðŸ§  Cognitive":             ["Uses things to pretend, like feeding a block to a doll as if it were food","Shows simple problem-solving, like standing on a stool to reach something","Follows two-step instructions like 'put the toy down and close the door'","Shows they know at least one color"],
    "ðŸƒ Physical & Movement":   ["Uses hands to twist things, like turning doorknobs or unscrewing lids","Takes some clothes off by themselves, like loose pants","Jumps off the ground with both feet","Turns book pages one at a time when you read to them"],
  },
  "3 Years": {
    "ðŸ’› Social & Emotional":    ["Calms down within 10 minutes after you leave, like at daycare drop-off","Notices other children and joins them to play"],
    "ðŸ—£ï¸ Language & Communication":["Talks with you in conversation using at least two back-and-forth exchanges","Asks 'who,' 'what,' 'where,' or 'why' questions","Says what action is happening in a picture or book when asked","Says first name when asked","Talks well enough for others to understand most of the time"],
    "ðŸ§  Cognitive":             ["Draws a circle when you show them how","Avoids touching hot objects like a stove when you warn them","Strings items together like large beads or macaroni"],
    "ðŸƒ Physical & Movement":   ["Puts on some clothes by themselves, like loose pants or a jacket","Uses a fork"],
  },
  "4 Years": {
    "ðŸ’› Social & Emotional":    ["Pretends to be something else during play (teacher, superhero, dog)","Asks to go play with children if none are around","Comforts others who are hurt or sad","Avoids danger, like not jumping from tall heights","Likes to be a 'helper'","Changes behavior based on where they are (place of worship vs. playground)"],
    "ðŸ—£ï¸ Language & Communication":["Says sentences with four or more words","Says some words from a song, story, or nursery rhyme","Talks about at least one thing that happened during their day","Answers simple questions like 'What is a coat for?'"],
    "ðŸ§  Cognitive":             ["Names a few colors of items","Tells what comes next in a well-known story","Draws a person with three or more body parts"],
    "ðŸƒ Physical & Movement":   ["Catches a large ball most of the time","Serves themselves food or pours water with adult supervision","Unbuttons some buttons","Holds a crayon or pencil between fingers and thumb (not in a fist)"],
  },
  "5 Years": {
    "ðŸ’› Social & Emotional":    ["Follows rules or takes turns when playing games with other children","Sings, dances, or acts for you","Does simple chores at home, like matching socks or clearing the table"],
    "ðŸ—£ï¸ Language & Communication":["Tells a story they heard or made up with at least two events","Answers questions about a book or story after you read or tell it","Keeps a conversation going with more than three back-and-forth exchanges","Uses or recognizes simple rhymes (bat-cat, ball-tall)"],
    "ðŸ§  Cognitive":             ["Counts to 10","Names some numbers between 1 and 5 when you point to them","Uses words about time like 'yesterday,' 'tomorrow,' 'morning,' or 'night'","Pays attention for 5 to 10 minutes during activities like story time"],
    "ðŸƒ Physical & Movement":   ["Writes some letters in their name","Names some letters when you point to them","Buttons some buttons","Hops on one foot"],
  },
};

const postpartumChecklist = [
  { category: "Physical Recovery", items: ["Perineal care / sitz baths daily","Monitor lochia (bleeding) -- heavy soaking is a red flag","Check C-section incision if applicable","Breast care -- lanolin for soreness, warm compresses for engorgement","Kegel exercises starting Day 1","Schedule 6-week postpartum OB checkup"] },
  { category: "Mental Health", items: ["Baby blues vs PPD -- know the difference","Talk to someone you trust daily","Sleep whenever humanly possible","Set boundaries with visitors","Reach out to provider if feeling hopeless beyond 2 weeks"] },
  { category: "Nutrition & Hydration", items: ["Drink water with every feeding session","Eat iron-rich foods (spinach, red meat, lentils)","Continue prenatal vitamins","Prioritize protein at every meal","Limit caffeine to 200mg/day if breastfeeding"] },
  { category: "Newborn Care Confidence", items: ["Safe sleep -- back, alone, firm flat surface","Umbilical cord care -- keep stump dry, fold diaper below it, sponge baths only until cord falls off naturally (usually 1-3 weeks). No soaking in water.","Hunger cues (rooting, hand-to-mouth, crying is late cue)","Normal newborn skin changes (milia, peeling, jaundice)","When to call pediatrician (fever > 100.4 degreesF in newborn)"] },
  { category: "Support & Resources", items: ["Identify your support person / village","Lactation consultant contact saved","Pediatrician contact saved","OB/Midwife after-hours line saved","Local mom group or app community joined"] },
];

const nurseTips = [
  { icon: "ðŸ’§", tip: "Kids need 5-8 cups of water daily depending on age and activity level." },
  { icon: "ðŸŒ¡ï¸", tip: "A fever over 104 degreesF (40 degreesC) in any child warrants immediate medical attention." },
  { icon: "ðŸ˜´", tip: "School-age children need 9-12 hours of sleep for optimal immune function." },
  { icon: "ðŸ¤§", tip: "Most colds resolve in 7-10 days. See a doctor if symptoms worsen after day 5." },
  { icon: "ðŸ’Š", tip: "Never give aspirin to children under 18 -- it can cause Reye's syndrome." },
  { icon: "ðŸ¥", tip: "Keep a list of all medications and dosages ready for every doctor visit." },
];

// Full AAP 2026 Immunization Schedule -- birth through 18 years
// Source: AAP "Recommended Childhood and Adolescent Immunization Schedule: United States, 2026"
// AAP no longer endorses the 2026 CDC schedule; this follows AAP recommendations
const vaccineSchedule = [
  // â”€â”€ AT BIRTH â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€
  {
    ageGroup: "At Birth",
    color: theme.accent,
    icon: "ðŸ‘¶",
    items: [
      { name: "Hepatitis B (HepB) -- Dose 1",  detail: "Administer within 24 hours of birth. Highly effective at preventing perinatal transmission.", isMed: false },
      { name: "Vitamin K injection",            detail: "Given at birth to prevent vitamin K deficiency bleeding (VKDB). Standard newborn care.", isMed: true  },
      { name: "Erythromycin eye ointment",      detail: "Applied to both eyes at birth to prevent neonatal conjunctivitis (ophthalmia neonatorum).", isMed: true  },
    ]
  },
  // â”€â”€ 1-2 MONTHS â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€
  {
    ageGroup: "1-2 Months",
    color: theme.orange,
    icon: "ðŸŒ±",
    items: [
      { name: "Hepatitis B (HepB) -- Dose 2", detail: "2nd dose at 1-2 months. Complete series by 6-18 months.", isMed: false },
    ]
  },
  // â”€â”€ 2 MONTHS â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€
  {
    ageGroup: "2 Months",
    color: theme.yellow,
    icon: "ðŸŒ¼",
    items: [
      { name: "RSV monoclonal antibody (nirsevimab)",           detail: "Passive immunization for RSV season. Protects infants from severe RSV -- leading cause of infant hospitalization.", isMed: false },
      { name: "DTaP -- Dose 1",                                  detail: "Diphtheria, tetanus, acellular pertussis (whooping cough). 5-dose series.", isMed: false },
      { name: "Hib (Haemophilus influenzae type b) -- Dose 1",  detail: "Prevents Hib meningitis, pneumonia, and epiglottitis.", isMed: false },
      { name: "PCV (Pneumococcal conjugate) -- Dose 1",         detail: "PCV15 or PCV20. Prevents pneumococcal pneumonia, meningitis, and ear infections.", isMed: false },
      { name: "IPV (Inactivated Poliovirus) -- Dose 1",         detail: "Protects against polio. 4-dose series.", isMed: false },
 { name: "RV (Rotavirus) -- Dose 1", detail: "Oral vaccine. Prevents rotavirus gastroenteritis. 2 or 3 dose series depending on brand.", isMed: false },
 { name: "COVID-19 -- Dose 1", detail: "AAP recommends starting COVID-19 vaccine series at 6 months. Discuss timing with your pediatrician.", isMed: false },
 ]
 },
 // 4 MONTHS 
 {
 ageGroup: "4 Months",
 color: theme.green,
 icon: "",
 items: [
 { name: "DTaP -- Dose 2", detail: "2nd dose of diphtheria, tetanus, pertussis vaccine.", isMed: false },
 { name: "Hib -- Dose 2", detail: "2nd dose of Haemophilus influenzae type b vaccine.", isMed: false },
 { name: "PCV -- Dose 2", detail: "2nd dose of pneumococcal conjugate vaccine.", isMed: false },
 { name: "IPV -- Dose 2", detail: "2nd dose of inactivated poliovirus vaccine.", isMed: false },
 { name: "RV -- Dose 2", detail: "2nd dose of rotavirus vaccine (oral).", isMed: false },
 { name: "COVID-19 -- Dose 2", detail: "2nd dose of COVID-19 vaccine series (4 weeks after dose 1).", isMed: false },
 ]
 },
 // 6 MONTHS 
 {
 ageGroup: "6 Months",
 color: theme.teal,
 icon: "",
 items: [
 { name: "Hepatitis B (HepB) -- Dose 3", detail: "Final dose of hepatitis B series. Complete by 18 months.", isMed: false },
 { name: "DTaP -- Dose 3", detail: "3rd dose of DTaP series.", isMed: false },
 { name: "Hib -- Dose 3", detail: "3rd dose (if using 3-dose brand).", isMed: false },
 { name: "PCV -- Dose 3", detail: "3rd dose of pneumococcal conjugate vaccine.", isMed: false },
 { name: "IPV -- Dose 3", detail: "3rd dose of inactivated poliovirus vaccine.", isMed: false },
 { name: "RV -- Dose 3", detail: "3rd dose (RV5 brand only -- 3-dose series).", isMed: false },
 { name: "Influenza (Flu) -- Annual", detail: "Annual flu vaccine begins at 6 months. Children under 9 receiving flu vaccine for the first time need 2 doses.", isMed: false },
 { name: "COVID-19 -- Dose 3 or booster", detail: "Complete primary series and begin annual boosters per current AAP guidance.", isMed: false },
 ]
 },
 // 12-15 MONTHS 
 {
 ageGroup: "12-15 Months",
 color: theme.blue,
 icon: "",
 items: [
 { name: "MMR -- Dose 1", detail: "Measles, mumps, and rubella. 2-dose series. First dose at 12-15 months.", isMed: false },
 { name: "Varicella (VAR) -- Dose 1", detail: "Chickenpox vaccine. 2-dose series. May use MMRV combination.", isMed: false },
 { name: "Hib -- Dose 3 or 4 (final)", detail: "Final dose of Hib series, depending on brand used.", isMed: false },
 { name: "PCV -- Dose 4", detail: "Final dose of pneumococcal conjugate vaccine.", isMed: false },
 { name: "Hepatitis A (HepA) -- Dose 1", detail: "AAP recommends HepA starting at 12-23 months. 2-dose series.", isMed: false },
 ]
 },
 // 15-18 MONTHS 
 {
 ageGroup: "15-18 Months",
 color: theme.purple,
 icon: "",
 items: [
 { name: "DTaP -- Dose 4", detail: "4th dose of DTaP, given 6 months after dose 3.", isMed: false },
 { name: "Hepatitis A (HepA) -- Dose 2", detail: "2nd and final dose of HepA, 6-18 months after dose 1.", isMed: false },
 ]
 },
 // 4-6 YEARS 
 {
 ageGroup: "4-6 Years",
 color: theme.coral,
 icon: "",
 items: [
 { name: "DTaP -- Dose 5", detail: "Final dose of DTaP series before school entry.", isMed: false },
 { name: "IPV -- Dose 4", detail: "Final dose of inactivated poliovirus vaccine.", isMed: false },
 { name: "MMR -- Dose 2", detail: "Final dose of MMR. Provides strong long-term immunity.", isMed: false },
 { name: "Varicella (VAR) -- Dose 2", detail: "Final dose of varicella (chickenpox) vaccine.", isMed: false },
 { name: "Influenza (Flu) -- Annual", detail: "Continue annual flu vaccination every year.", isMed: false },
 ]
 },
 // 11-12 YEARS 
 {
 ageGroup: "11-12 Years",
 color: theme.accent,
 icon: "",
 items: [
 { name: "Tdap", detail: "Booster for tetanus, diphtheria, and pertussis. Replaces a Td dose.", isMed: false },
 { name: "HPV -- Dose 1", detail: "Human papillomavirus vaccine. AAP recommends starting at 9-12 years. 2-dose series if started before 15.", isMed: false },
 { name: "MenACWY -- Dose 1", detail: "Meningococcal vaccine protecting against serogroups A, C, W, Y.", isMed: false },
 { name: "MenB", detail: "Meningococcal B vaccine. Discuss timing with pediatrician.", isMed: false },
 { name: "Influenza (Flu) -- Annual", detail: "Continue annual flu vaccination.", isMed: false },
 { name: "COVID-19 -- Annual booster", detail: "Annual updated COVID-19 booster per AAP guidance.", isMed: false },
 ]
 },
 // 13-18 YEARS 
 {
 ageGroup: "13-18 Years",
 color: theme.green,
 icon: "",
 items: [
 { name: "HPV -- Dose 2 (or Dose 2 & 3)", detail: "Complete HPV series. 3 doses needed if series started at 15+.", isMed: false },
 { name: "MenACWY -- Dose 2", detail: "Booster dose at 16 years.", isMed: false },
 { name: "Influenza (Flu) -- Annual", detail: "Continue annual flu vaccination through adolescence.", isMed: false },
 { name: "COVID-19 -- Annual booster", detail: "Annual updated COVID-19 booster.", isMed: false },
 ]
 },
];

const momHealthTips = [
  { icon: "", tip: "Postpartum depression affects 1 in 7 moms. Feeling overwhelmed is not weakness -- reach out to your provider." },
  { icon: "", tip: "Breastfeeding moms need an extra 16 oz of water daily. Aim for at least 13 cups total per day." },
  { icon: "", tip: "Sleep deprivation affects hormone regulation, mood, and immunity. Sleep when baby sleeps whenever possible." },
  { icon: "", tip: "Postpartum nutrition matters. Focus on iron-rich foods, calcium, and omega-3s to support recovery and milk supply." },
  { icon: "", tip: "Even 10 minutes of gentle movement daily can significantly improve postpartum mood and energy levels." },
  { icon: "", tip: "Don't skip your 6-week postpartum checkup -- it's your time to discuss recovery, mental health, and contraception." },
];

const typeIcon = (t) => {
 if (t === "Doctor/Medical") return "";
 if (t === "Dentist") return "";
 if (t === "Therapy") return "";
 if (t === "Sports/Activity") return "";
 if (t === "School") return "";
 if (t === "Playdate") return "";
 if (t === "Vaccination") return "";
 if (t === "Lab/Test") return "";
 return "";
};

const DAYS = ["Sun","Mon","Tue","Wed","Thu","Fri","Sat"];
const MONTHS = ["January","February","March","April","May","June","July","August","September","October","November","December"];

const severityColor = sv => sv === "Mild" ? theme.green : sv === "Moderate" ? theme.yellow : theme.coral;
const moodColor = m => m === "Great"? theme.green : m === "Good" ? theme.blue : m === "Okay" ? theme.yellow : theme.coral;
const flowColor = f => f === "Light"? theme.yellow: f === "Medium" ? theme.accent : theme.coral;

// Breastfeeding Side Timer 
function BreastfeedingTimer({ onSave }) {
 const [leftSecs, setLeftSecs] = useState(0);
 const [rightSecs, setRightSecs] = useState(0);
 const [activeSide, setActiveSide] = useState(null); // "Left" | "Right" | null
 const [lastSide, setLastSide] = useState(null);
 const [saved, setSaved] = useState(false);
 const intervalRef = useRef(null);

 useEffect(() => {
 if (activeSide) {
 intervalRef.current = setInterval(() => {
 if (activeSide === "Left") setLeftSecs(s => s + 1);
 if (activeSide === "Right") setRightSecs(s => s + 1);
 }, 1000);
 } else {
 clearInterval(intervalRef.current);
 }
 return () => clearInterval(intervalRef.current);
 }, [activeSide]);

 const fmt = (secs) => {
 const m = Math.floor(secs / 60);
 const s = secs % 60;
 return `${String(m).padStart(2,"0")}:${String(s).padStart(2,"0")}`;
 };

 const toggleSide = (side) => {
 if (activeSide === side) {
 setActiveSide(null);
 setLastSide(side);
 } else {
 setActiveSide(side);
 setLastSide(side);
 }
 setSaved(false);
 };

 const reset = () => {
 setActiveSide(null);
 setLeftSecs(0);
 setRightSecs(0);
 setLastSide(null);
 setSaved(false);
 clearInterval(intervalRef.current);
 };

 const totalSecs = leftSecs + rightSecs;
 const totalMins = Math.round(totalSecs / 60);

 const handleSave = () => {
 if (totalSecs === 0) return;
 const now = new Date();
 const date = now.toISOString().split("T")[0];
 const time = now.toTimeString().slice(0,5);
 const side = leftSecs > 0 && rightSecs > 0 ? "Both"
 : leftSecs > 0 ? "Left"
 : "Right";
 onSave({
 date, time,
 type: "Breastfeed",
 side,
 duration: totalMins,
 leftMins: Math.round(leftSecs/60),
 rightMins: Math.round(rightSecs/60),
 oz: "",
 formulaBrand: "",
 notes: `Left: ${fmt(leftSecs)} . Right: ${fmt(rightSecs)}`,
 });
 setSaved(true);
 reset();
 };

 const th = {
 accent:"#b5836a", purple:"#8f8aa0", green:"#7a9e87", blue:"#7a96a8",
 muted:"#8a8480", text:"#1a1a1a", border:"#e8e2db", yellow:"#c9a96e",
 };

 return (
 <div style={{ background:"linear-gradient(135deg,#faf8f5,#f5f0ea)", border:`1px solid ${th.accent}44`, borderRadius:8, padding:20, marginBottom:20 }}>
 <div style={{ fontWeight:500, fontSize:16, marginBottom:4 }}>Breastfeeding Timer</div>
 <div style={{ fontSize:12, color:th.muted, marginBottom:16 }}>
 Tap a side to start. Tap again to pause. Switch sides anytime.
 {lastSide && !activeSide && <span style={{ color:th.accent, fontWeight:500 }}> Last side: {lastSide}</span>}
 </div>

 {/* Side buttons */}
 <div style={{ display:"flex", gap:12, marginBottom:16 }}>
 {["Left","Right"].map(side => {
 const secs = side === "Left" ? leftSecs : rightSecs;
 const active = activeSide === side;
 const hasTime = secs > 0;
 const color = side === "Left" ? th.accent : th.purple;
 return (
 <button
 key={side}
 onClick={() => toggleSide(side)}
 style={{
 flex:1, padding:"16px 12px", borderRadius:6,
 background: active ? color : hasTime ? `${color}18` : "#fff",
 border:`2px solid ${active ? color : hasTime ? `${color}66` : th.border}`,
 cursor:"pointer", transition:"all 0.2s",
 boxShadow: active ? `0 4px 20px ${color}55` : "none",
 }}>
 <div style={{ fontSize:28, marginBottom:4 }}>{side === "Left" ? "" : ""}</div>
 <div style={{ fontWeight:500, fontSize:14, color: active ? "#fff" : color }}>
 {side} Side
 </div>
 <div style={{
 fontSize:28, fontWeight:500, fontFamily:"monospace",
 color: active ? "#fff" : hasTime ? color : th.muted,
 marginTop:6, letterSpacing:1,
 }}>
 {fmt(secs)}
 </div>
 <div style={{ fontSize:11, color: active ? "rgba(255,255,255,0.8)" : th.muted, marginTop:4 }}>
 {active ? " Tap to pause" : secs > 0 ? " Tap to resume" : " Tap to start"}
 </div>
 </button>
 );
 })}
 </div>

 {/* Total + progress */}
 {totalSecs > 0 && (
 <div style={{ marginBottom:14 }}>
 <div style={{ display:"flex", justifyContent:"space-between", marginBottom:6 }}>
 <div style={{ fontSize:13, color:th.muted }}>Total time</div>
 <div style={{ fontWeight:500, fontSize:14, color:th.text }}>{fmt(totalSecs)}</div>
 </div>
 {/* Side split bar */}
 <div style={{ background:th.border, borderRadius:999, height:10, overflow:"hidden", display:"flex" }}>
 {leftSecs > 0 && (
 <div style={{ width:`${(leftSecs/totalSecs)*100}%`, background:`linear-gradient(90deg,${th.accent},#ff6b9d)`, transition:"width 0.3s" }} />
 )}
 {rightSecs > 0 && (
 <div style={{ flex:1, background:`linear-gradient(90deg,${th.purple},#a030e0)`, transition:"flex 0.3s" }} />
 )}
 </div>
 <div style={{ display:"flex", justifyContent:"space-between", marginTop:4 }}>
 <div style={{ fontSize:11, color:th.accent, fontWeight:500 }}> Left {fmt(leftSecs)}</div>
 <div style={{ fontSize:11, color:th.purple, fontWeight:500 }}>Right {fmt(rightSecs)} </div>
 </div>
 </div>
 )}

 {/* Nurse tip: which side next */}
 {lastSide && !activeSide && totalSecs === 0 && (
 <div style={{ background:`${th.green}15`, border:`1px solid ${th.green}33`, borderRadius:6, padding:"8px 12px", marginBottom:12, fontSize:12, color:th.text }}>
 <span style={{fontWeight:500}}>Nurse tip:</span> Start your next feeding on the <span style={{fontWeight:500}}>{lastSide === "Left" ? "Right" : "Left"}</span> side -- always alternate to ensure both sides are equally stimulated and drained.
 </div>
 )}

 {/* Action buttons */}
 <div style={{ display:"flex", gap:10 }}>
 {totalSecs > 0 && (
 <button
 onClick={handleSave}
 style={{ flex:1, padding:"12px", borderRadius:999, background:`linear-gradient(135deg,${th.accent},${th.purple})`, color:"#fff", border:"none", cursor:"pointer", fontWeight:500, fontSize:14, boxShadow:`0 3px 12px ${th.accent}44` }}>
 Save Session ({totalMins} min)
 </button>
 )}
 {totalSecs > 0 && (
 <button
 onClick={reset}
 style={{ padding:"12px 18px", borderRadius:999, background:"transparent", color:th.muted, border:`1px solid ${th.border}`, cursor:"pointer", fontSize:13, fontWeight:500 }}>
 Reset
 </button>
 )}
 </div>

 {saved && (
 <div style={{ marginTop:10, textAlign:"center", fontWeight:500, color:th.green, fontSize:14 }}>
 Session saved!
 </div>
 )}
 </div>
 );
}

// Full Sleep Program 
// Full Sleep Program 
const SLEEP_PROGRAM = {
 "0-3m": {
 label:"Newborn (0-3 months)", total:"14-17 hrs", night:"8-9 hrs", naps:"4-5 naps/day", napDur:"30-120 min",
 about:"Newborns have no established circadian rhythm yet. Sleep is driven entirely by hunger, typically every 2-3 hours. This stage is about survival, not schedules. Your only job is to respond to your baby and rest when you can.",
 schedule:[
 {time:"7:00 AM", label:"Wake and feed"},
 {time:"8:30 AM", label:"Nap 1 (45-90 min)"},
 {time:"10:30 AM", label:"Wake and feed"},
 {time:"12:00 PM", label:"Nap 2 (45-90 min)"},
 {time:"2:00 PM", label:"Wake and feed"},
 {time:"3:30 PM", label:"Nap 3 (30-60 min)"},
 {time:"5:00 PM", label:"Wake and feed"},
 {time:"6:00 PM", label:"Nap 4 - catnap (30-45 min)"},
 {time:"7:00 PM", label:"Wake and feed"},
 {time:"8:00 PM", label:"Bedtime feed and settle"},
 ],
 nurseNote:"There is no sleep training at this age. Newborns cannot self-soothe -- their nervous systems are not developed enough. Responding to your baby is not creating bad habits. It is building secure attachment.",
 methods:null,
 weeklyPlan:[
 {week:"Weeks 1-2", focus:"Survival mode", desc:"Feed on demand, skin-to-skin as much as possible. Sleep wherever baby sleeps safely. Do not attempt any schedule."},
 {week:"Weeks 3-4", focus:"Gentle rhythm", desc:"Begin distinguishing day and night. Keep daytime feeds in bright light with noise. Nighttime feeds quiet, dark, and boring."},
 {week:"Weeks 5-6", focus:"Awake windows", desc:"Watch for sleepy cues at 45-60 minute awake windows. Overtiredness makes sleep worse. Put baby down before they get fussy."},
 {week:"Weeks 7-8", focus:"Bedtime routine", desc:"Introduce a simple 3-step routine -- feed, swaddle, white noise. Consistency signals sleep is coming even at this age."},
 {week:"Weeks 9-12", focus:"Longer nights", desc:"Many babies consolidate their longest sleep stretch at night. Keep nights dark and quiet. Some babies sleep 4-6 hour stretches by 12 weeks."},
 ]
 },
 "4-6m": {
 label:"Infant (4-6 months)", total:"12-16 hrs", night:"10-12 hrs", naps:"3 naps/day", napDur:"45-90 min",
 about:"This is the sweet spot for beginning gentle sleep training. Circadian rhythms are maturing, babies can start learning to fall asleep independently, and longer nights are biologically possible. Many sleep regressions occur at 4 months due to a shift in sleep cycles.",
 schedule:[
 {time:"7:00 AM", label:"Wake and feed"},
 {time:"9:00 AM", label:"Nap 1 (45-75 min)"},
 {time:"11:00 AM", label:"Wake and feed"},
 {time:"1:00 PM", label:"Nap 2 (60-90 min)"},
 {time:"3:00 PM", label:"Wake and feed"},
 {time:"4:30 PM", label:"Nap 3 - catnap (30-45 min)"},
 {time:"5:15 PM", label:"Wake and feed"},
 {time:"6:30 PM", label:"Bedtime routine begins"},
 {time:"7:00 PM", label:"Bedtime"},
 ],
 nurseNote:"The 4-month sleep regression is real and driven by neurological development. Sleep cycles mature to match adult patterns -- meaning baby wakes briefly between cycles and must learn to connect them independently.",
 methods:["gentle","ferber","chair"],
 weeklyPlan:[
 {week:"Week 1", focus:"Establish bedtime routine", desc:"Pick a consistent 20-30 minute routine: bath, feed, book, song, bed. Same order every night. Aim for 7:00-7:30 PM bedtime."},
 {week:"Week 2", focus:"Drowsy but awake", desc:"Begin putting baby down drowsy but not fully asleep. This teaches them to fall asleep in their sleep environment -- the key to independent sleep."},
 {week:"Week 3", focus:"Begin chosen method", desc:"Start your chosen sleep training method consistently. The first 3 nights are hardest. Inconsistency makes it take longer."},
 {week:"Week 4", focus:"Nap training", desc:"Once nights improve, apply the same method to naps. Naps take longer to consolidate than nights -- be patient."},
 {week:"Weeks 5-6", focus:"Consolidation", desc:"Most babies show significant improvement by now. If not, check wake windows, feeding schedule, and room environment."},
 ]
 },
 "7-12m": {
 label:"Infant (7-12 months)", total:"12-16 hrs", night:"10-12 hrs", naps:"2 naps/day", napDur:"60-90 min",
 about:"Two solid naps anchor the day. Most babies this age are capable of sleeping 10-12 hours at night without feeding. Separation anxiety peaks around 8-10 months and can temporarily disrupt sleep even in well-established sleepers.",
 schedule:[
 {time:"7:00 AM", label:"Wake and feed"},
 {time:"9:00 AM", label:"Nap 1 (60-90 min)"},
 {time:"10:30 AM", label:"Wake and feed"},
 {time:"1:00 PM", label:"Nap 2 (60-90 min)"},
 {time:"3:00 PM", label:"Wake and feed"},
 {time:"5:00 PM", label:"Dinner"},
 {time:"6:30 PM", label:"Bedtime routine begins"},
 {time:"7:00 PM", label:"Bedtime"},
 ],
 nurseNote:"Separation anxiety is developmentally normal and does not mean sleep training has failed. Brief check-ins and a consistent routine help baby feel secure even when you are not in the room.",
 methods:["gentle","ferber","chair"],
 weeklyPlan:[
 {week:"Week 1", focus:"Audit the schedule", desc:"Ensure awake windows are 2.5-3.5 hours. An undertired or overtired baby will fight sleep. Adjust nap timing before attempting any training."},
 {week:"Week 2", focus:"Strengthen routine", desc:"A predictable 20-minute routine is your greatest tool. Bath, massage, feed, book, song, bed -- same order every night."},
 {week:"Week 3", focus:"Night weaning if ready", desc:"Most babies 7 months and older do not need night feeds nutritionally. If your pediatrician agrees, begin gradually reducing night feeds."},
 {week:"Week 4", focus:"Nap transitions", desc:"Some babies begin dropping to one nap between 10-12 months. Signs: consistently fighting one nap, taking a long time to fall asleep."},
 {week:"Weeks 5-6", focus:"Maintenance", desc:"Illness, travel, and developmental leaps will cause temporary disruptions -- return to your routine as quickly as possible."},
 ]
 },
 "13-36m": {
 label:"Toddler (1-3 years)", total:"11-14 hrs", night:"10-12 hrs", naps:"1 nap/day", napDur:"60-120 min",
 about:"One solid afternoon nap supports nighttime sleep. Toddlers are capable of understanding simple rules and expectations about sleep. Boundaries, consistency, and a calm predictable routine are your most powerful tools.",
 schedule:[
 {time:"7:00 AM", label:"Wake"},
 {time:"8:00 AM", label:"Breakfast"},
 {time:"12:30 PM", label:"Lunch"},
 {time:"1:00 PM", label:"Nap (60-120 min)"},
 {time:"3:00 PM", label:"Wake from nap"},
 {time:"5:30 PM", label:"Dinner"},
 {time:"6:30 PM", label:"Bedtime routine begins"},
 {time:"7:00 PM", label:"Bedtime"},
 ],
 nurseNote:"Toddlers test boundaries -- including at bedtime. This is developmentally normal. Clear, calm, consistent responses to bedtime protests are more effective than engaging with negotiations.",
 methods:["gentle","ferber","chair","toddler"],
 weeklyPlan:[
 {week:"Week 1", focus:"Set clear expectations", desc:"Use simple language: After stories, we say goodnight and you stay in your bed. A visual bedtime chart helps toddlers understand the routine."},
 {week:"Week 2", focus:"Bedtime pass", desc:"Give your toddler one physical bedtime pass they can use once for one request. This dramatically reduces curtain calls while giving them autonomy."},
 {week:"Week 3", focus:"Night wakings", desc:"For night wakings, use your chosen method. Brief, boring responses discourage waking. Avoid bringing toddler to your bed unless that is your intention consistently."},
 {week:"Week 4", focus:"Nap transition planning", desc:"If your toddler is 2.5-3 years and fighting naps, begin transitioning to quiet time -- 45-60 minutes in their room with books or quiet toys."},
 {week:"Weeks 5-6", focus:"Big kid bed transition", desc:"If moving from crib to bed, do it at a stable time. Keep everything else the same. A toddler clock that shows when it is okay to get up is very effective."},
 ]
 },
};

const SLEEP_METHODS = {
 gentle: {
 name:"Gentle / No-Cry Method", color:"#7a9e87", best:"Babies of all ages, parents who prefer minimal crying",
 desc:"Focuses on gradually reducing parental presence while providing comfort. Takes longer but involves very little crying. Ideal for sensitive babies and parents who find it difficult to hear crying.",
 steps:[
 "Establish a consistent calming bedtime routine of 20-30 minutes",
 "Feed or rock to drowsy but not fully asleep -- then transfer to crib",
 "If baby cries, comfort with voice, hand on chest, or picking up briefly",
 "Gradually reduce the amount of help you provide each night",
 "Move toward baby falling asleep with just your voice, then independently",
 ],
 timeline:"2-6 weeks for full results",
 source:"Based on Dr. Elizabeth Pantley No-Cry Sleep Solution"
 },
 ferber: {
 name:"Ferber / Graduated Extinction", color:"#7a96a8", best:"Infants 4+ months, parents who can tolerate short periods of crying",
 desc:"Also called check and console. You put baby down awake and check in at gradually increasing intervals. Crying decreases significantly within 3-7 nights for most babies.",
 steps:[
 "Complete bedtime routine and put baby down awake",
 "Leave the room. If baby cries, wait the prescribed interval before checking",
 "Day 1: check at 3, 5, 10 minutes -- keep increasing the last interval",
 "Day 2: check at 5, 10, 12 minutes",
 "Day 3+: increase intervals by 2 minutes each night",
 "Check-ins are brief -- 1-2 minutes, verbal reassurance only, no picking up",
 ],
 timeline:"3-7 nights for most babies",
 source:"Based on Dr. Richard Ferber Solve Your Child Sleep Problems"
 },
 chair: {
 name:"Sleep Lady Shuffle / Chair Method", color:"#8f8aa0", best:"Infants 6+ months, parents who want to stay present",
 desc:"You sit in a chair next to the crib while baby falls asleep, gradually moving further away every 3 nights until you are out of the room. A middle ground between gentle and Ferber.",
 steps:[
 "Complete bedtime routine and put baby down awake",
 "Sit in a chair next to the crib -- shush and pat but do not pick up",
 "Nights 1-3: chair right next to the crib",
 "Nights 4-6: move chair halfway to the door",
 "Nights 7-9: move chair to the doorway",
 "Nights 10-12: move chair just outside the door, out of sight",
 ],
 timeline:"10-14 nights",
 source:"Based on Kim West The Sleep Lady Good Night Sleep Tight"
 },
 toddler: {
 name:"Toddler Boundary Method", color:"#c9a96e", best:"Toddlers 18 months+, particularly strong-willed children",
 desc:"Uses clear verbal expectations, a visual routine chart, and the bedtime pass system. Combines behavioral psychology with toddler needs for autonomy and predictability.",
 steps:[
 "Create a simple visual bedtime chart with pictures of each step",
 "Review the chart together each evening -- toddler checks off steps",
 "Give one physical bedtime pass -- they can use it once for one request",
 "If they leave the room without the pass, calmly and silently return them",
 "Praise morning success: You stayed in your bed all night!",
 "Use a toddler OK-to-wake clock to set a clear morning boundary",
 ],
 timeline:"1-3 weeks",
 source:"Based on Dr. Patrick Friman research on the Bedtime Pass and AAP behavioral sleep guidelines"
 }
};


function AISleepPlanner({ kid, sleepLog }) {
 const [activeTab, setActiveTab] = useState("program");
 const [method, setMethod] = useState(null);
 const [plan, setPlan] = useState(null);
 const [loading, setLoading] = useState(false);
 const [error, setError] = useState(null);
 const [expanded, setExpanded] = useState(false);
 const [weekOpen, setWeekOpen] = useState(null);

 const ageMonths = kid.dob
 ? Math.floor((new Date() - new Date(kid.dob)) / (1000*60*60*24*30.44))
 : kid.age * 12;

 const ageKey = ageMonths < 4 ? "0-3m" : ageMonths < 7 ? "4-6m" : ageMonths < 13 ? "7-12m" : "13-36m";
 const prog = SLEEP_PROGRAM[ageKey];
 const recentLogs = sleepLog.slice(-10);
 const hasEnoughData = recentLogs.length >= 3;

 const th = {
 accent:"#b5836a", green:"#7a9e87", purple:"#8f8aa0", yellow:"#c9a96e",
 blue:"#7a96a8", coral:"#c0614a", muted:"#8a8480", text:"#1a1a1a", border:"#e8e2db"
 };

 const generatePlan = async () => {
 setLoading(true); setError(null); setPlan(null);
 const logs = recentLogs.map(s => s.date + ": " + s.type + " (" + s.duration + " min)").join(", ");
 const meth = method ? SLEEP_METHODS[method].name : "None";
 const prompt = "Pediatric sleep specialist. Child: " + kid.name + ", " + ageMonths + "mo. " + prog.label + ". Total " + prog.total + " Night " + prog.night + " Naps " + prog.naps + ". Method: " + meth + ". Log: " + (logs || "none") + ". JSON only: {summary,bedtime,wakeTime,naps:[{label,time,duration}],totalSleep,tips:[],warnings:[],source}";
 try {
 const res = await fetch("https://api.anthropic.com/v1/messages", {
 method:"POST", headers:{"Content-Type":"application/json"},
 body:JSON.stringify({model:"claude-sonnet-4-20250514", max_tokens:1000, messages:[{role:"user",content:prompt}]})
 });
 const data = await res.json();
 const raw = data.content?.map(b => b.text||"").join("").replace(/```json|```/g,"").trim();
 setPlan(JSON.parse(raw));
 } catch(e) { setError("Unable to generate plan. Please try again."); }
 setLoading(false);
 };

 const tabs = [{id:"program",label:"Sleep Program"},{id:"schedule",label:"Daily Schedule"},{id:"training",label:"Sleep Training"},{id:"ai",label:"AI Planner"}];

 return (
 <div style={{marginBottom:20}}>
 <div style={{marginBottom:16}}>
 <div style={{fontWeight:400,fontSize:28,fontFamily:"'Cormorant Garamond',serif",fontStyle:"italic",marginBottom:4}}>
 {kid.name}&apos;s Sleep Program
 </div>
 <div style={{fontSize:10,color:th.muted,letterSpacing:"0.12em",textTransform:"uppercase",fontFamily:"'Inter',sans-serif"}}>
 {prog.label} &middot; Premium Feature
 </div>
 </div>

 <div style={{display:"flex",gap:4,marginBottom:16,background:"#faf8f5",border:"1px solid " + th.border,borderRadius:6,padding:4}}>
 {tabs.map(t => (
 <button key={t.id} onClick={() => setActiveTab(t.id)} style={{flex:1,padding:"8px 4px",borderRadius:4,background:activeTab===t.id?th.accent:"transparent",color:activeTab===t.id?"#fff":th.muted,border:"none",cursor:"pointer",fontSize:10,fontWeight:500,letterSpacing:"0.04em",textTransform:"uppercase",fontFamily:"'Inter',sans-serif"}}>
 {t.label}
 </button>
 ))}
 </div>

 {activeTab === "program" && (
 <div>
 <div style={{background:"#ffffff",border:"1px solid "+th.border,borderRadius:6,padding:20,marginBottom:12,borderLeft:"3px solid "+th.accent}}>
 <div style={{fontSize:10,color:th.muted,letterSpacing:"0.12em",textTransform:"uppercase",fontFamily:"'Inter',sans-serif",marginBottom:10}}>About This Stage</div>
 <p style={{margin:"0 0 14px",fontSize:13,lineHeight:1.9,color:th.text,fontFamily:"'Inter',sans-serif"}}>{prog.about}</p>
 <div style={{display:"flex",flexWrap:"wrap",gap:8}}>
 {[{l:"Total Sleep",v:prog.total,c:th.purple},{l:"Night Sleep",v:prog.night,c:th.blue},{l:"Naps",v:prog.naps,c:th.accent},{l:"Nap Length",v:prog.napDur,c:th.green}].map((g,i) => (
 <div key={i} style={{background:g.c+"10",border:"1px solid "+g.c+"28",borderRadius:6,padding:"8px 14px"}}>
 <div style={{fontSize:10,color:th.muted,fontWeight:500,letterSpacing:"0.08em",textTransform:"uppercase",fontFamily:"'Inter',sans-serif"}}>{g.l}</div>
 <div style={{fontSize:16,fontWeight:300,color:g.c,fontFamily:"'Inter',sans-serif"}}>{g.v}</div>
 </div>
 ))}
 </div>
 </div>
 <div style={{background:"#faf8f5",border:"1px solid "+th.border,borderRadius:6,padding:16,marginBottom:12}}>
 <div style={{fontSize:10,color:th.muted,letterSpacing:"0.12em",textTransform:"uppercase",fontFamily:"'Inter',sans-serif",marginBottom:8}}>A Note From Your Nurse</div>
 <p style={{margin:0,fontSize:14,lineHeight:1.8,color:th.text,fontFamily:"'Cormorant Garamond',serif",fontStyle:"italic"}}>{prog.nurseNote}</p>
 </div>
 <div style={{fontSize:10,color:th.muted,letterSpacing:"0.14em",textTransform:"uppercase",fontFamily:"'Inter',sans-serif",marginBottom:10}}>Week by Week Plan</div>
 {prog.weeklyPlan.map((w,i) => (
 <div key={i} onClick={() => setWeekOpen(weekOpen===i?null:i)} style={{background:"#ffffff",border:"1px solid "+th.border,borderRadius:6,padding:14,marginBottom:8,cursor:"pointer"}}>
 <div style={{display:"flex",justifyContent:"space-between",alignItems:"center"}}>
 <div>
 <div style={{fontSize:10,color:th.muted,letterSpacing:"0.08em",textTransform:"uppercase",fontFamily:"'Inter',sans-serif"}}>{w.week}</div>
 <div style={{fontSize:13,fontWeight:500,color:th.text,fontFamily:"'Inter',sans-serif",marginTop:2}}>{w.focus}</div>
 </div>
 <div style={{fontSize:11,color:th.muted}}>{weekOpen===i ? "" : ""}</div>
 </div>
 {weekOpen===i && <p style={{margin:"10px 0 0",fontSize:13,lineHeight:1.8,color:th.muted,fontFamily:"'Inter',sans-serif"}}>{w.desc}</p>}
 </div>
 ))}
 <div style={{fontSize:10,color:th.muted,marginTop:8,fontFamily:"'Inter',sans-serif",textAlign:"center"}}>Source: AAP/AASM Pediatric Sleep Guidelines &middot; Always consult your pediatrician</div>
 </div>
 )}

 {activeTab === "schedule" && (
 <div>
 <div style={{background:"#ffffff",border:"1px solid "+th.border,borderRadius:6,padding:20,marginBottom:12}}>
 <div style={{fontSize:10,color:th.muted,letterSpacing:"0.12em",textTransform:"uppercase",fontFamily:"'Inter',sans-serif",marginBottom:14}}>Sample Daily Schedule &mdash; {prog.label}</div>
 {prog.schedule.map((item,i) => {
 const isNap=item.label.toLowerCase().includes("nap");
 const isBed=item.label.toLowerCase().includes("bedtime");
 const isWake=item.label.toLowerCase().includes("wake");
 const col=isNap?th.purple:isBed?th.blue:isWake?th.yellow:th.green;
 return (
 <div key={i} style={{display:"flex",alignItems:"center",gap:14,padding:"10px 0",borderBottom:i<prog.schedule.length-1?"1px solid "+th.border:"none"}}>
 <div style={{width:70,fontSize:12,color:th.muted,fontFamily:"'Inter',sans-serif",flexShrink:0}}>{item.time}</div>
 <div style={{width:3,height:32,borderRadius:999,background:col,flexShrink:0}} />
 <div style={{fontSize:13,color:th.text,fontFamily:"'Inter',sans-serif"}}>{item.label}</div>
 </div>
 );
 })}
 </div>
 <div style={{background:"#faf8f5",border:"1px solid "+th.border,borderRadius:6,padding:14}}>
 <p style={{margin:0,fontSize:12,lineHeight:1.8,color:th.muted,fontFamily:"'Inter',sans-serif"}}>This is a sample schedule, not a rigid prescription. Adjust by 30-60 minutes to fit your family. Watch your baby&#39;s sleepy cues over the clock. Every baby is different.</p>
 </div>
 </div>
 )}

 {activeTab === "training" && (
 <div>
 {ageKey === "0-3m" ? (
 <div style={{background:"#faf8f5",border:"1px solid "+th.border,borderRadius:6,padding:20}}>
 <div style={{fontWeight:400,fontSize:22,fontFamily:"'Cormorant Garamond',serif",fontStyle:"italic",marginBottom:10}}>Not yet &mdash; and that is okay.</div>
 <p style={{fontSize:13,lineHeight:1.9,color:th.text,fontFamily:"'Inter',sans-serif",margin:"0 0 12px"}}>Sleep training is not developmentally appropriate before 4 months. Newborns cannot self-soothe. Any crying at this age requires a response.</p>
 <p style={{fontSize:13,lineHeight:1.9,color:th.muted,fontFamily:"'Inter',sans-serif",margin:0}}>Focus on establishing a simple bedtime routine now. The groundwork you lay in these weeks makes sleep training much easier when the time comes.</p>
 </div>
 ) : (
 <div>
 <div style={{fontSize:10,color:th.muted,letterSpacing:"0.12em",textTransform:"uppercase",fontFamily:"'Inter',sans-serif",marginBottom:12}}>Choose Your Method</div>
 {(prog.methods||[]).map(m => {
 const met=SLEEP_METHODS[m];
 const sel=method===m;
 return (
 <div key={m} onClick={() => setMethod(sel?null:m)} style={{background:sel?met.color+"12":"#ffffff",border:"1px solid "+(sel?met.color:th.border),borderRadius:6,padding:16,marginBottom:10,cursor:"pointer"}}>
 <div style={{display:"flex",justifyContent:"space-between",alignItems:"center",marginBottom:sel?10:0}}>
 <div>
 <div style={{fontSize:13,fontWeight:500,color:sel?met.color:th.text,fontFamily:"'Inter',sans-serif"}}>{met.name}</div>
 <div style={{fontSize:11,color:th.muted,marginTop:2,fontFamily:"'Inter',sans-serif"}}>Best for: {met.best}</div>
 </div>
 <div style={{width:18,height:18,borderRadius:"50%",border:"1px solid "+(sel?met.color:th.border),background:sel?met.color:"transparent",display:"flex",alignItems:"center",justifyContent:"center"}}>
 {sel && <div style={{width:8,height:8,borderRadius:"50%",background:"#fff"}} />}
 </div>
 </div>
 {sel && (
 <div>
 <p style={{margin:"0 0 10px",fontSize:13,lineHeight:1.8,color:th.text,fontFamily:"'Inter',sans-serif"}}>{met.desc}</p>
 <div style={{fontSize:10,color:th.muted,letterSpacing:"0.1em",textTransform:"uppercase",fontFamily:"'Inter',sans-serif",marginBottom:8}}>How to do it</div>
 {met.steps.map((step,si) => (
 <div key={si} style={{display:"flex",gap:10,marginBottom:6}}>
 <div style={{width:18,height:18,borderRadius:3,background:met.color,color:"#fff",display:"flex",alignItems:"center",justifyContent:"center",fontSize:9,fontWeight:500,flexShrink:0}}>{si+1}</div>
 <div style={{fontSize:12,color:th.muted,lineHeight:1.7,fontFamily:"'Inter',sans-serif"}}>{step}</div>
 </div>
 ))}
 <div style={{marginTop:10,padding:"8px 12px",background:met.color+"10",borderRadius:4}}>
 <div style={{fontSize:10,color:th.muted,letterSpacing:"0.08em",textTransform:"uppercase",fontFamily:"'Inter',sans-serif",marginBottom:4}}>Expected timeline</div>
 <div style={{fontSize:12,color:met.color,fontFamily:"'Inter',sans-serif"}}>{met.timeline}</div>
 </div>
 <div style={{marginTop:8,fontSize:10,color:th.muted,fontFamily:"'Inter',sans-serif",fontStyle:"italic"}}>{met.source}</div>
 </div>
 )}
 </div>
 );
 })}
 {!method && <div style={{background:"#faf8f5",border:"1px solid "+th.border,borderRadius:6,padding:14,fontSize:12,color:th.muted,fontFamily:"'Inter',sans-serif",lineHeight:1.7}}>Tap any method above to learn more. Select one then use the AI Planner tab for a personalized plan.</div>}
 </div>
 )}
 </div>
 )}

 {activeTab === "ai" && (
 <div>
 <div style={{background:"linear-gradient(135deg,#f5f0ea,#ede8e0)",border:"1px solid "+th.purple+"28",borderRadius:6,padding:20,marginBottom:16}}>
 <div style={{fontSize:10,color:th.muted,letterSpacing:"0.12em",textTransform:"uppercase",fontFamily:"'Inter',sans-serif",marginBottom:8}}>AI Sleep Planner &mdash; Premium</div>
 <p style={{margin:"0 0 14px",fontSize:12,color:th.muted,lineHeight:1.7,fontFamily:"'Inter',sans-serif"}}>Powered by Claude AI &middot; AAP/AASM guidelines{method?" + "+SLEEP_METHODS[method].name:""}</p>
 {!hasEnoughData && <div style={{background:th.yellow+"15",border:"1px solid "+th.yellow+"33",borderRadius:4,padding:"8px 12px",marginBottom:14,fontSize:12,color:th.text,fontFamily:"'Inter',sans-serif"}}>Log at least 3 sleep sessions for a personalized plan.</div>}
 <button onClick={generatePlan} disabled={loading} style={{width:"100%",padding:"11px",borderRadius:4,background:loading?"#e0dbd5":th.accent,color:"#fff",border:"none",cursor:loading?"not-allowed":"pointer",fontSize:10,fontWeight:500,letterSpacing:"0.08em",textTransform:"uppercase",fontFamily:"'Inter',sans-serif"}}>
 {loading?"Generating...":plan?"Regenerate Plan":"Generate Sleep Plan"}
 </button>
 {error && <div style={{marginTop:10,fontSize:12,color:th.coral}}>{error}</div>}
 </div>
 {plan && (
 <div style={{background:"#ffffff",border:"1px solid "+th.border,borderRadius:6,padding:20}}>
 <div style={{display:"flex",justifyContent:"space-between",alignItems:"center",marginBottom:14}}>
 <div style={{fontWeight:400,fontSize:24,fontFamily:"'Cormorant Garamond',serif",fontStyle:"italic"}}>{kid.name}&apos;s Plan</div>
 <button onClick={() => setExpanded(!expanded)} style={{background:"none",border:"none",color:th.muted,cursor:"pointer",fontSize:11,fontFamily:"'Inter',sans-serif"}}>{expanded?"Hide":"Details"}</button>
 </div>
 <div style={{background:th.purple+"08",border:"1px solid "+th.purple+"22",borderRadius:6,padding:"10px 14px",marginBottom:14,fontSize:13,lineHeight:1.8,color:th.text,fontFamily:"'Inter',sans-serif"}}>{plan.summary}</div>
 <div style={{fontSize:10,color:th.muted,letterSpacing:"0.12em",textTransform:"uppercase",fontFamily:"'Inter',sans-serif",marginBottom:10}}>Recommended Schedule</div>
 <div style={{display:"flex",flexDirection:"column",gap:8,marginBottom:14}}>
 {[{l:"Wake Up",t:plan.wakeTime,c:th.yellow},...(plan.naps||[]).map(n=>({l:n.label,t:n.time+" - "+n.duration,c:th.purple})),{l:"Bedtime",t:plan.bedtime,c:th.blue},{l:"Total Sleep",t:plan.totalSleep,c:th.green}].map((item,i) => (
 <div key={i} style={{display:"flex",alignItems:"center",gap:12,padding:"10px 14px",background:item.c+"0a",border:"1px solid "+item.c+"22",borderRadius:6}}>
 <div style={{width:3,height:32,borderRadius:999,background:item.c,flexShrink:0}} />
 <div>
 <div style={{fontSize:10,color:th.muted,letterSpacing:"0.06em",textTransform:"uppercase",fontFamily:"'Inter',sans-serif"}}>{item.l}</div>
 <div style={{fontSize:13,color:th.text,fontFamily:"'Inter',sans-serif",marginTop:2}}>{item.t}</div>
 </div>
 </div>
 ))}
 </div>
 {expanded && plan.tips && plan.tips.map((tip,i) => (
 <div key={i} style={{display:"flex",gap:10,padding:"8px 0",borderBottom:i<plan.tips.length-1?"1px solid "+th.border:"none"}}>
 <div style={{width:3,borderRadius:999,background:th.accent,flexShrink:0}} />
 <div style={{fontSize:13,lineHeight:1.7,color:th.text,fontFamily:"'Inter',sans-serif"}}>{tip}</div>
 </div>
 ))}
 </div>
 )}
 </div>
 )}
 </div>
 );
}


// Stable top-level components (must be outside App to prevent keyboard dismiss) 

const inputStyle = { background:"#faf8f5", border:"1px solid #e8e2db", borderRadius:6, padding:"10px 14px", color:"#1a1a1a", fontSize:13, width:"100%", outline:"none", boxSizing:"border-box", fontFamily:"'Inter',sans-serif" };
const labelStyle = { fontSize:10, color:"#8a8480", marginBottom:5, display:"block", fontWeight:500, letterSpacing:"0.08em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif" };

function FormField({ label, field, type="text", options, form, setForm }) {
 return (
 <div style={{ marginBottom:14 }}>
 <label style={labelStyle}>{label}</label>
 {options
 ? <select style={inputStyle} value={form[field]||""} onChange={e=>setForm(prev=>({...prev,[field]:e.target.value}))}><option value="">Select...</option>{options.map(o=><option key={o}>{o}</option>)}</select>
 : <input style={inputStyle} type={type} value={form[field]||""} onChange={e=>setForm(prev=>({...prev,[field]:e.target.value}))} />}
 </div>
 );
}

function EntryModal({ modal, form, setForm, setModal, saveEntry }) {
 if (!modal) return null;
 return (
 <div style={{ position:"fixed", inset:0, background:"rgba(20,18,16,0.55)", display:"flex", alignItems:"center", justifyContent:"center", zIndex:200, padding:24, backdropFilter:"blur(4px)" }}
 onClick={()=>setModal(null)}>
 <div style={{ background:"#fff", border:"1px solid #f0e4d7", borderRadius:24, padding:28, width:"100%", maxWidth:480, boxShadow:"0 8px 32px rgba(0,0,0,0.1)", maxHeight:"90vh", overflowY:"auto" }}
 onClick={e=>e.stopPropagation()}>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:20 }}>
 <h3 style={{ margin:0, fontSize:18, fontWeight:500 }}>{modal.editing?" Edit Entry":" New Entry"}</h3>
 <button onClick={()=>setModal(null)} style={{ background:"none", border:"none", color:"#8a8480", cursor:"pointer", fontSize:20 }}></button>
 </div>
 {modal.fields.map(f=><FormField key={f.field} {...f} form={form} setForm={setForm} />)}
 <div style={{ display:"flex", gap:10, marginTop:20 }}>
 <button style={{ padding:"10px 22px", borderRadius:4, background:theme.accent, color:"#fff", border:"none", cursor:"pointer", fontSize:11, fontWeight:500, letterSpacing:"0.06em", textTransform:"uppercase", boxShadow:"none", fontFamily:"'Inter',sans-serif" }} onClick={saveEntry}>
 {modal.editing?"Save Changes":"Add Entry"}
 </button>
 <button style={{ padding:"10px 18px", borderRadius:4, background:"transparent", color:theme.accent, border:`1px solid ${theme.accent}`, cursor:"pointer", fontSize:11, fontWeight:500, letterSpacing:"0.06em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif" }} onClick={()=>setModal(null)}>
 Cancel
 </button>
 </div>
 </div>
 </div>
 );
}

function DeleteModal({ confirmDelete, setConfirmDelete, deleteEntry }) {
 if (!confirmDelete) return null;
 return (
 <div style={{ position:"fixed", inset:0, background:"rgba(20,18,16,0.55)", display:"flex", alignItems:"center", justifyContent:"center", zIndex:200, padding:24, backdropFilter:"blur(4px)" }}
 onClick={()=>setConfirmDelete(null)}>
 <div style={{ background:"#fff", border:"1px solid #f0e4d7", borderRadius:24, padding:28, width:"100%", maxWidth:360, boxShadow:"0 8px 32px rgba(0,0,0,0.1)", textAlign:"center" }}
 onClick={e=>e.stopPropagation()}>
 <div style={{ fontSize:36, marginBottom:12 }}></div>
 <h3 style={{ margin:"0 0 8px", fontWeight:500 }}>Delete this entry?</h3>
 <p style={{ color:"#8a8480", margin:"0 0 24px", fontSize:14 }}>This will be permanently removed.</p>
 <div style={{ display:"flex", gap:10, justifyContent:"center" }}>
 <button style={{ padding:"10px 22px", borderRadius:4, background:theme.coral, color:"#fff", border:"none", cursor:"pointer", fontSize:11, fontWeight:500, letterSpacing:"0.06em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif" }} onClick={deleteEntry}>Yes, Delete</button>
 <button style={{ padding:"10px 18px", borderRadius:4, background:"transparent", color:theme.accent, border:`1px solid ${theme.accent}`, cursor:"pointer", fontSize:11, fontWeight:500, letterSpacing:"0.06em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif" }} onClick={()=>setConfirmDelete(null)}>Cancel</button>
 </div>
 </div>
 </div>
 );
}

function EntryCard({ item, dataKey, label, fields, kidScoped=false, children, openEdit, setConfirmDelete, c }) {
 return (
 <div style={{ ...c.card, position:"relative" }}>
 <div style={{ position:"absolute", top:14, right:14, display:"flex", gap:4 }}>
 <button style={c.iconBtn(theme.blue)} onClick={()=>openEdit(item, dataKey, fields, dataKey, kidScoped)}></button>
 <button style={c.iconBtn(theme.coral)} onClick={()=>setConfirmDelete({ dataKey, id:item.id, label })}></button>
 </div>
 <div style={{ paddingRight:60 }}>{children}</div>
 </div>
 );
}

function PageHeader({ title, btnLabel, btnColor, onAdd }) {
 const col = btnColor || theme.accent;
 return (
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:20, flexWrap:"wrap", gap:10 }}>
 <h2 style={{ margin:0, fontWeight:500 }}>{title}</h2>
 {btnLabel && <button style={{ padding:"10px 22px", borderRadius:4, background:col, color:"#fff", border:"none", cursor:"pointer", fontSize:11, fontWeight:500, letterSpacing:"0.06em", textTransform:"uppercase", boxShadow:"none", whiteSpace:"nowrap", fontFamily:"'Inter',sans-serif" }} onClick={onAdd}>{btnLabel}</button>}
 </div>
 );
}

function InfoBanner({ children, gradient }) {
 const bg = gradient || "linear-gradient(135deg,#faf8f5,#f5f0ea)";
 return (
 <div style={{ background:bg, border:"none", borderRadius:8, padding:20, marginBottom:16, boxShadow:"0 2px 8px rgba(0,0,0,0.05)" }}>
 <p style={{ margin:0, fontSize:13, color:"#8a8480", lineHeight:1.7 }}>{children}</p>
 </div>
 );
}

const MOTIVATIONS = [
 { quote:"You are doing better than you think.", author:"A reminder for every mama" },
 { quote:"The days are long but the years are short.", author:"Gretchen Rubin" },
 { quote:"You do not have to be perfect to be an amazing mom.", author:"A reminder for every mama" },
 { quote:"Motherhood is the greatest thing and the hardest thing.", author:"Ricki Lake" },
 { quote:"There is no way to be a perfect mother, but a million ways to be a good one.", author:"Jill Churchill" },
 { quote:"A mother's love endures through all.", author:"Washington Irving" },
 { quote:"Rest when you need to. You are not a machine.", author:"A reminder for every mama" },
 { quote:"Asking for help is not a weakness -- it is wisdom.", author:"A reminder for every mama" },
 { quote:"You were made for this, even on the days it does not feel like it.", author:"A reminder for every mama" },
 { quote:"Taking care of yourself is taking care of your family.", author:"A reminder for every mama" },
 { quote:"Behind every great child is a mother who was pretty sure she was failing.", author:"A reminder for every mama" },
 { quote:"Your calm is contagious. So is your love.", author:"A reminder for every mama" },
 { quote:"Some days you just have to create your own sunshine.", author:"A reminder for every mama" },
 { quote:"You are your child's whole world.", author:"A reminder for every mama" },
 { quote:"Every day you show up is a good day.", author:"A reminder for every mama" },
 { quote:"Nourishing yourself in a way that helps you blossom is attainable.", author:"Deborah Day" },
 { quote:"You cannot pour from an empty cup. Take care of yourself first.", author:"A reminder for every mama" },
 { quote:"Progress, not perfection.", author:"A reminder for every mama" },
 { quote:"The work you do as a mother is seen, even when it feels invisible.", author:"A reminder for every mama" },
 { quote:"You are raising a human being. That is extraordinary.", author:"A reminder for every mama" },
 { quote:"Be gentle with yourself -- you are a child of the universe.", author:"Max Ehrmann" },
 { quote:"Even the hardest days end.", author:"A reminder for every mama" },
 { quote:"Your love is the safest place your child will ever know.", author:"A reminder for every mama" },
 { quote:"It is okay to not have it all figured out.", author:"A reminder for every mama" },
 { quote:"Small steps forward are still steps forward.", author:"A reminder for every mama" },
 { quote:"You matter beyond your role as a mother.", author:"A reminder for every mama" },
 { quote:"Grace over guilt -- always.", author:"A reminder for every mama" },
 { quote:"The love you give your children echoes for generations.", author:"A reminder for every mama" },
 { quote:"You are enough, exactly as you are.", author:"A reminder for every mama" },
 { quote:"Today, just do the next right thing.", author:"A reminder for every mama" },
 { quote:"The fact that you worry about being a good mother means you already are one.", author:"Jodi Picoult" },
];

function DailyMotivation() {
 const idx = new Date().getDate() % MOTIVATIONS.length;
 const mot = MOTIVATIONS[idx];
 return (
 <div style={{ background:"#faf8f5", border:"1px solid #e8e2db", borderLeft:"3px solid #b5836a", borderRadius:6, padding:"18px 20px", marginBottom:16 }}>
 <div style={{ fontSize:10, fontWeight:500, letterSpacing:"0.14em", textTransform:"uppercase", color:"#8a8480", fontFamily:"'Inter',sans-serif", marginBottom:10 }}>
 Daily Note
 </div>
 <div style={{ fontSize:22, fontWeight:400, fontFamily:"'Cormorant Garamond',serif", fontStyle:"italic", color:"#1a1a1a", lineHeight:1.5, marginBottom:10 }}>
 &ldquo;{mot.quote}&rdquo;
 </div>
 <div style={{ fontSize:11, color:"#8a8480", letterSpacing:"0.06em", fontFamily:"'Inter',sans-serif" }}>
 &mdash; {mot.author}
 </div>
 </div>
 );
}


// â”€â”€ Visit Summary Scanner â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€
function VisitScanner({ kid, onSave, onClose }) {
  const [image,     setImage]     = useState(null);
  const [imageData, setImageData] = useState(null);
  const [loading,   setLoading]   = useState(false);
  const [extracted, setExtracted] = useState(null);
  const [edited,    setEdited]    = useState(null);
  const [error,     setError]     = useState(null);
  const [consent,   setConsent]   = useState(false);
  const fileRef = React.useRef(null);

  const handleFile = (e) => {
    const file = e.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = (ev) => {
      setImage(ev.target.result);
      setImageData(ev.target.result.split(",")[1]);
      setExtracted(null); setEdited(null); setError(null);
    };
    reader.readAsDataURL(file);
  };

  const scan = async () => {
    if (!imageData || !consent) return;
    setLoading(true); setError(null);
    const prompt = "You are a medical records assistant helping a mother log information from an after-visit summary for her child " + kid.name + ". Read the document and extract the following. Respond ONLY with valid JSON, no markdown: {date,doctor,clinic,reason,diagnosis,followUp,medications,notes}";
    try {
      const res  = await fetch("https://api.anthropic.com/v1/messages", {
        method:"POST", headers:{"Content-Type":"application/json"},
        body: JSON.stringify({ model:"claude-sonnet-4-20250514", max_tokens:1000,
          messages:[{ role:"user", content:[
            { type:"image", source:{ type:"base64", media_type:"image/jpeg", data:imageData }},
            { type:"text",  text:prompt }
          ]}]
        })
      });
      const data = await res.json();
      const text = data.content?.map(b=>b.text||"").join("").replace(/```json|```/g,"").trim();
      const parsed = JSON.parse(text);
      setExtracted(parsed); setEdited(parsed);
    } catch(e) { setError("Could not read the document. Please try a clearer photo or enter details manually."); }
    setLoading(false);
  };

  const fields = [
    {label:"Date",                   field:"date",        type:"date"},
    {label:"Doctor / Provider",      field:"doctor"},
    {label:"Clinic / Hospital",      field:"clinic"},
    {label:"Reason for Visit",       field:"reason"},
    {label:"Diagnosis",              field:"diagnosis"},
    {label:"Follow-up Instructions", field:"followUp"},
    {label:"Medications Prescribed", field:"medications"},
    {label:"Notes",                  field:"notes"},
  ];

  const th = { accent:"#b5836a", green:"#7a9e87", yellow:"#c9a96e", blue:"#7a96a8", coral:"#c0614a", muted:"#8a8480", text:"#1a1a1a", border:"#e8e2db", purple:"#8f8aa0" };

  return (
    <div style={{ position:"fixed", inset:0, background:"rgba(26,26,26,0.6)", display:"flex", alignItems:"center", justifyContent:"center", zIndex:300, padding:20 }} onClick={onClose}>
      <div style={{ background:"#ffffff", border:"1px solid #e8e2db", borderRadius:8, padding:28, width:"100%", maxWidth:520, maxHeight:"92vh", overflowY:"auto", boxShadow:"0 8px 32px rgba(0,0,0,0.12)" }} onClick={e=>e.stopPropagation()}>

        <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:20 }}>
          <div>
            <div style={{ fontWeight:400, fontSize:24, fontFamily:"'Cormorant Garamond',serif", fontStyle:"italic" }}>Scan Visit Summary</div>
            <div style={{ fontSize:10, color:th.muted, letterSpacing:"0.08em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif", marginTop:2 }}>AI-powered &middot; for {kid.name}</div>
          </div>
          <button onClick={onClose} style={{ background:"none", border:"none", color:th.muted, cursor:"pointer", fontSize:20 }}>&#x2715;</button>
        </div>

        {/* Privacy notice + consent */}
        <div style={{ background:"#f3f6f8", border:"1px solid #7a96a820", borderRadius:6, padding:16, marginBottom:16 }}>
          <div style={{ fontSize:10, color:th.muted, letterSpacing:"0.12em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif", marginBottom:10 }}>Privacy Notice</div>
          <p style={{ margin:"0 0 10px", fontSize:12, lineHeight:1.8, color:th.text, fontFamily:"'Inter',sans-serif" }}>
            When you scan a document, the image is sent securely over an encrypted HTTPS connection to our AI service (Anthropic) to extract the visit information. <strong>The image is never stored</strong> -- only the text fields you review and save are kept in your account.
          </p>
          <div style={{ background:"#c9a96e14", border:"1px solid #c9a96e33", borderRadius:4, padding:"10px 12px", marginBottom:12 }}>
            <div style={{ fontSize:10, color:th.yellow, fontFamily:"'Inter',sans-serif", letterSpacing:"0.06em", textTransform:"uppercase", marginBottom:4 }}>Before you scan</div>
            <div style={{ fontSize:12, color:th.text, lineHeight:1.7, fontFamily:"'Inter',sans-serif" }}>If your document contains insurance numbers or Social Security numbers, consider covering those before scanning. Only the medical visit details are needed.</div>
          </div>
          <div style={{ display:"flex", alignItems:"flex-start", gap:10 }}>
            <input type="checkbox" id="scanConsent" checked={consent} onChange={e=>setConsent(e.target.checked)} style={{ marginTop:3, accentColor:th.accent, width:14, height:14, flexShrink:0, cursor:"pointer" }} />
            <label htmlFor="scanConsent" style={{ fontSize:12, color:th.text, lineHeight:1.7, fontFamily:"'Inter',sans-serif", cursor:"pointer" }}>
              I understand this image will be sent securely to Anthropic for text extraction and will not be stored. I consent to this processing.
            </label>
          </div>
        </div>

        {/* How it works */}
        {!image && (
          <div style={{ background:"#faf8f5", border:"1px solid #e8e2db", borderRadius:6, padding:16, marginBottom:16 }}>
            <div style={{ fontSize:10, color:th.muted, letterSpacing:"0.12em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif", marginBottom:10 }}>How it works</div>
            {["Take a photo or upload your after-visit summary, discharge paper, or vaccination record","Claude AI reads the document and extracts the key details","Review and edit the extracted fields","Save directly to the visit log"].map((step,i) => (
              <div key={i} style={{ display:"flex", gap:12, marginBottom:8, alignItems:"flex-start" }}>
                <div style={{ width:20, height:20, borderRadius:3, background:th.accent, color:"#fff", display:"flex", alignItems:"center", justifyContent:"center", fontSize:10, fontWeight:500, flexShrink:0, fontFamily:"'Inter',sans-serif" }}>{i+1}</div>
                <div style={{ fontSize:12, color:th.muted, lineHeight:1.6, fontFamily:"'Inter',sans-serif" }}>{step}</div>
              </div>
            ))}
          </div>
        )}

        {/* Upload area */}
        {!image ? (
          <div onClick={()=>{ if(consent) fileRef.current?.click(); }}
            style={{ border:"1.5px dashed "+(consent?th.accent:th.border), borderRadius:6, padding:40, textAlign:"center", cursor:consent?"pointer":"not-allowed", background:consent?"#faf8f5":"#f5f4f2", marginBottom:16, opacity:consent?1:0.6, transition:"all 0.2s" }}>
            <div style={{ fontWeight:400, fontSize:20, fontFamily:"'Cormorant Garamond',serif", fontStyle:"italic", marginBottom:6, color:consent?"#1a1a1a":th.muted }}>
              {consent ? "Upload or take a photo" : "Check the consent box above to continue"}
            </div>
            <div style={{ fontSize:11, color:th.muted, letterSpacing:"0.04em", fontFamily:"'Inter',sans-serif" }}>After-visit summary &middot; Discharge paper &middot; Vaccination record &middot; Lab results</div>
            <input ref={fileRef} type="file" accept="image/*" capture="environment" style={{ display:"none" }} onChange={handleFile} />
          </div>
        ) : (
          <div style={{ marginBottom:16 }}>
            <img src={image} alt="Visit document" style={{ width:"100%", borderRadius:6, border:"1px solid #e8e2db", maxHeight:200, objectFit:"cover" }} />
            <div style={{ display:"flex", gap:8, marginTop:10 }}>
              <button style={{ padding:"10px 18px", borderRadius:4, background:th.accent, color:"#fff", border:"none", cursor:loading||!consent?"not-allowed":"pointer", fontSize:11, fontWeight:500, letterSpacing:"0.06em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif", opacity:loading||!consent?0.6:1 }} onClick={scan} disabled={loading||!consent}>
                {loading ? "Reading document..." : extracted ? "Re-scan" : "Extract Information"}
              </button>
              <button style={{ padding:"10px 18px", borderRadius:4, background:"transparent", color:th.muted, border:"1px solid #e8e2db", cursor:"pointer", fontSize:11, fontWeight:500, letterSpacing:"0.06em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif" }} onClick={()=>{ setImage(null); setImageData(null); setExtracted(null); setEdited(null); }}>
                Different photo
              </button>
            </div>
          </div>
        )}

        {loading && (
          <div style={{ textAlign:"center", padding:"20px 0", color:th.muted }}>
            <div style={{ fontWeight:400, fontFamily:"'Cormorant Garamond',serif", fontStyle:"italic", fontSize:20, marginBottom:4 }}>Reading your document...</div>
            <div style={{ fontSize:11, color:th.muted, fontFamily:"'Inter',sans-serif", letterSpacing:"0.06em" }}>Claude AI is extracting visit information</div>
          </div>
        )}

        {error && <div style={{ background:"#c0614a10", border:"1px solid #c0614a33", borderRadius:6, padding:14, marginBottom:16, fontSize:12, color:th.coral, fontFamily:"'Inter',sans-serif", lineHeight:1.7 }}>{error}</div>}

        {extracted && edited && !loading && (
          <div>
            <div style={{ fontSize:10, color:th.green, letterSpacing:"0.12em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif", marginBottom:14, display:"flex", alignItems:"center", gap:8 }}>
              <div style={{ width:6, height:6, borderRadius:"50%", background:th.green }} /> Information extracted -- review and edit before saving
            </div>
            {fields.map(f => (
              <div key={f.field} style={{ marginBottom:14 }}>
                <label style={{ fontSize:10, color:th.muted, marginBottom:5, display:"block", fontWeight:500, letterSpacing:"0.08em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif" }}>{f.label}</label>
                <input style={{ background:"#faf8f5", border:"1px solid #e8e2db", borderRadius:6, padding:"10px 14px", color:"#1a1a1a", fontSize:13, width:"100%", outline:"none", boxSizing:"border-box", fontFamily:"'Inter',sans-serif" }}
                  type={f.type||"text"} value={edited[f.field]||""} onChange={e=>setEdited(prev=>({...prev,[f.field]:e.target.value}))} />
              </div>
            ))}
            <div style={{ display:"flex", gap:10, marginTop:20 }}>
              <button style={{ padding:"10px 22px", borderRadius:4, background:th.accent, color:"#fff", border:"none", cursor:"pointer", fontSize:11, fontWeight:500, letterSpacing:"0.06em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif" }} onClick={()=>onSave(edited)}>Save to Visit Log</button>
              <button style={{ padding:"10px 18px", borderRadius:4, background:"transparent", color:th.accent, border:"1px solid "+th.accent, cursor:"pointer", fontSize:11, fontWeight:500, letterSpacing:"0.06em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif" }} onClick={onClose}>Cancel</button>
            </div>
          </div>
        )}
      </div>
    </div>
  );
}

// Load fonts
if (typeof document !== "undefined" && !document.getElementById("mot-fonts")) {
 const link = document.createElement("link");
 link.id = "mot-fonts";
 link.rel = "stylesheet";
 link.href = "https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,600;1,400;1,600&family=Inter:wght@300;400;500;600;700;800&display=swap";
 document.head.appendChild(link);
}

export default function App() {
 const today = new Date().toISOString().split("T")[0];
 const todayDate = new Date();

 const [mainTab, setMainTab] = useState("calendar");
 const [view, setView] = useState("dashboard");
 const [momView, setMomView] = useState("momDashboard");
 const [kids, setKids] = useState(initialKids);
 const [selectedKid,setSelectedKid]= useState(initialKids[0]);

 // Calendar state
 const [events, setEvents] = useState(initialEvents);
 const [calMonth, setCalMonth] = useState(todayDate.getMonth());
 const [calYear, setCalYear] = useState(todayDate.getFullYear());
 const [selectedDate, setSelectedDate] = useState(null);
 const [calView, setCalView] = useState("month"); // "month" | "list"
 const [filterMember, setFilterMember] = useState("all");

 // Kids data
 const [symptoms, setSymptoms] = useState([{ id:1, kidId:1, date:"2026-05-07", symptom:"Runny nose", severity:"Mild", notes:"Clear discharge" },{ id:2, kidId:2, date:"2026-05-05", symptom:"Headache", severity:"Moderate", notes:"After school" }]);
 const [meds, setMeds] = useState([{ id:1, kidId:1, name:"Children's Tylenol", dose:"5ml", freq:"Every 6hrs", startDate:"2026-05-07", active:true },{ id:2, kidId:2, name:"Vitamin D", dose:"400 IU", freq:"Daily", startDate:"2026-01-01", active:true }]);
 const [visits, setVisits] = useState([{ id:1, kidId:1, date:"2026-04-10", doctor:"Dr. Patel", reason:"Annual checkup", notes:"All clear" },{ id:2, kidId:2, date:"2026-03-22", doctor:"Dr. Nguyen", reason:"Ear infection", notes:"Amoxicillin 10 days" }]);
 const [growth, setGrowth] = useState([{ id:1, kidId:1, date:"2026-04-10", height:102, weight:16.5, headCirc:51 },{ id:2, kidId:2, date:"2026-03-22", height:138, weight:32, headCirc:null }]);
 const [vaccines, setVaccines] = useState([{ id:1, kidId:1, name:"DTaP", date:"2024-09-01" },{ id:2, kidId:2, name:"Flu", date:"2025-10-15" }]);
 const [kidVitals, setKidVitals] = useState([{ id:1, kidId:1, date:"2026-04-10", temp:98.6, hr:100, rr:24, bp:"90/60", o2:99, notes:"Well visit" }]);
 const [kidLabs, setKidLabs] = useState([{ id:1, kidId:1, date:"2026-04-10", test:"Hemoglobin", result:"11.5", unit:"g/dL", normal:"11-14", notes:"" }]);
 const [milestones, setMilestones] = useState([{ id:1, kidId:1, age:"4 Years", milestone:"Hops on one foot", achieved:true, date:"2026-03-01", notes:"" }]);
 const [feedings, setFeedings] = useState([{ id:1, kidId:1, date:"2026-05-09", time:"07:00", type:"Bottle", amount:"4oz", notes:"Finished well" }]);
 const [diapers, setDiapers] = useState([{ id:1, kidId:1, date:"2026-05-09", time:"07:30", type:"Wet", notes:"" },{ id:2, kidId:1, date:"2026-05-09", time:"10:00", type:"Dirty", notes:"Yellow, seedy" }]);
 const [kidSleep, setKidSleep] = useState([{ id:1, kidId:1, date:"2026-05-09", type:"Nap", start:"13:00", end:"14:30", duration:90, notes:"Good nap" }]);
 const [kidAllergies, setKidAllergies] = useState([{ id:1, kidId:1, allergen:"Peanuts", category:"Food", severity:"Severe", reaction:"Hives, facial swelling", diagnosed:"2025-06-01", epiPen:"Yes", actionPlan:"Administer EpiPen, call 911", notes:"Confirmed by allergist" }]);
 const [kidFirsts, setKidFirsts] = useState([
 { id:1, kidId:1, title:"First Smile", category:"Social", date:"2026-02-14", ageAtTime:"2 months", witnesses:"Mom & Dad", story:"Smiled at mama during morning feed -- the whole room lit up.", momFeeling:"I cried happy tears for 10 minutes straight " },
 { id:2, kidId:1, title:"First Laugh", category:"Social", date:"2026-03-20", ageAtTime:"3 months", witnesses:"Mom", story:"Laughed out loud when I blew raspberries on her tummy.", momFeeling:"Pure joy -- I laughed harder than she did!" },
 ]);

 // Mom data
 const [feedingSessions, setFeedingSessions] = useState([{ id:1, date:"2026-05-09", time:"06:30", type:"Breastfeed", side:"Left", duration:15, oz:"", formulaBrand:"", notes:"Good latch" },{ id:2, date:"2026-05-09", time:"09:00", type:"Pump", side:"Both", duration:20, oz:"4", formulaBrand:"", notes:"4oz total" },{ id:3, date:"2026-05-09", time:"12:00", type:"Formula Bottle", side:"N/A", duration:"", oz:"4", formulaBrand:"Similac 360 Total Care", notes:"Finished full bottle" }]);
 const [waterLog, setWaterLog] = useState([{ id:1, date:"2026-05-09", cups:3, time:"08:00" },{ id:2, date:"2026-05-09", cups:2, time:"11:00" }]);
 const [nutritionLog, setNutritionLog] = useState([{ id:1, date:"2026-05-09", meal:"Breakfast", foods:"Oatmeal, berries", protein:"Yes", iron:"No", calcium:"Yes", notes:"" }]);
 const [momMeds, setMomMeds] = useState([{ id:1, name:"Prenatal Vitamin", dose:"1 tablet", freq:"Daily", startDate:"2026-01-01", active:true },{ id:2, name:"Iron Supplement", dose:"65mg", freq:"Daily", startDate:"2026-03-01", active:true }]);
 const [momHealth, setMomHealth] = useState([{ id:1, date:"2026-05-09", mood:"Good", sleep:5, painLevel:2, notes:"Feeling more rested" }]);
 const [momVitals, setMomVitals] = useState([{ id:1, date:"2026-05-09", bp:"118/76", hr:72, temp:98.4, weight:145, notes:"Morning reading" }]);
 const [momLabs, setMomLabs] = useState([{ id:1, date:"2026-04-01", test:"Hemoglobin", result:"11.2", unit:"g/dL", normal:"12-16", notes:"Slight anemia" }]);
 const [cycles, setCycles] = useState([{ id:1, startDate:"2026-04-10", endDate:"2026-04-14", flow:"Medium", symptoms:"Mild cramping", notes:"" }]);
 const [momAllergies, setMomAllergies] = useState([{ id:1, allergen:"Penicillin", category:"Medication", severity:"Severe", reaction:"Anaphylaxis", diagnosed:"2010-01-01", epiPen:"Yes", actionPlan:"No penicillin or related antibiotics. EpiPen on hand.", notes:"Confirmed allergy -- note in all medical records" }]);
 const [momVisits, setMomVisits] = useState([{ id:1, date:"2026-04-01", doctor:"Dr. Rivera", clinic:"Women's Health Associates", reason:"6-week postpartum checkup", diagnosis:"Healing well", followUp:"Return in 3 months", medications:"", notes:"Cleared for exercise. Discussed contraception options." }]);
 const [pumpSessions, setPumpSessions] = useState([
 { id:1, date:"2026-05-09", time:"06:00", duration:20, leftOz:2.5, rightOz:2.5, totalOz:5, stored:"Fridge", bagLabel:"05/09 6am", notes:"Good output" },
 { id:2, date:"2026-05-09", time:"10:00", duration:18, leftOz:2, rightOz:2, totalOz:4, stored:"Fridge", bagLabel:"05/09 10am", notes:"" },
 { id:3, date:"2026-05-09", time:"14:00", duration:20, leftOz:2, rightOz:3, totalOz:5, stored:"Freezer", bagLabel:"05/09 2pm", notes:"Froze extra" },
 ]);
 const [milkInventory, setMilkInventory] = useState([
 { id:1, oz:5, stored:"Fridge", pumped:"2026-05-09", expires:"2026-05-13", label:"05/09 6am", used:false },
 { id:2, oz:4, stored:"Fridge", pumped:"2026-05-09", expires:"2026-05-13", label:"05/09 10am", used:false },
 { id:3, oz:5, stored:"Freezer", pumped:"2026-05-09", expires:"2027-05-09", label:"05/09 2pm", used:false },
 { id:4, oz:4.5, stored:"Freezer", pumped:"2026-05-08", expires:"2027-05-08", label:"05/08 pm", used:false },
 ]);
 const [checklistDone, setChecklistDone] = useState({});

 const todayWater = waterLog.filter(w => w.date === today);
 const totalCupsToday = todayWater.reduce((s, w) => s + Number(w.cups), 0);
 const waterGoal = 13;
 const waterPct = Math.min(100, Math.round((totalCupsToday / waterGoal) * 100));

 const [modal, setModal] = useState(null);
 const [form, setForm] = useState({});
 const [showAddKid, setShowAddKid] = useState(false);
 const [showVisitScanner, setShowVisitScanner] = useState(false);
 const [showMamaScanner, setShowMamaScanner] = useState(false);
 const [ppSection, setPpSection] = useState(null);
 const [ilSection, setIlSection] = useState(null);
 const [newKid, setNewKid] = useState({ name:"", dob:"", avatar:"", bloodType:"O+" });
 const [expandedMilestone, setExpandedMilestone]= useState(null);
 const [confirmDelete, setConfirmDelete] = useState(null);
 const [eventDetail, setEventDetail] = useState(null);
 const [showUseModal, setShowUseModal] = useState(false);
 const [useOz, setUseOz] = useState("");
 const [useNote, setUseNote] = useState("");

 // Pumping computed values 
 const fridgeOz = milkInventory.filter(m=>!m.used && m.stored==="Fridge").reduce((s,m)=>s+(parseFloat(m.oz)||0),0);
 const freezerOz = milkInventory.filter(m=>!m.used && m.stored==="Freezer").reduce((s,m)=>s+(parseFloat(m.oz)||0),0);
 const totalAvail = fridgeOz + freezerOz;
 const todayPumped = pumpSessions.filter(s=>s.date===today).reduce((s,p)=>s+(parseFloat(p.totalOz)||0),0);

 const handleUse = () => {
 let remaining = parseFloat(useOz) || 0;
 if (remaining <= 0) return;
 const sorted = [...milkInventory].filter(m=>!m.used).sort((a,b)=>{
 if (a.stored==="Fridge" && b.stored==="Freezer") return -1;
 if (a.stored==="Freezer" && b.stored==="Fridge") return 1;
 return new Date(a.pumped)-new Date(b.pumped);
 });
 const updated = [...milkInventory];
 for (const item of sorted) {
 if (remaining <= 0) break;
 const idx = updated.findIndex(m=>m.id===item.id);
 if (parseFloat(item.oz) <= remaining) {
 updated[idx] = { ...updated[idx], used:true, usedDate:today, usedNote:useNote };
 remaining -= parseFloat(item.oz);
 } else {
 updated[idx] = { ...updated[idx], oz:(parseFloat(item.oz)-remaining).toFixed(1) };
 remaining = 0;
 }
 }
 setMilkInventory(updated);
 setUseOz(""); setUseNote(""); setShowUseModal(false);
 };

 // Member helpers 
 const allMembers = [
 { id: "mom", name: "Mama", avatar: "", color: MEMBER_COLORS[0] },
 ...kids.map((k, i) => ({ id: k.id, name: k.name, avatar: k.avatar, color: MEMBER_COLORS[i + 1] || "#999" })),
 ];

 const memberColor = (memberId) => allMembers.find(m => String(m.id) === String(memberId))?.color || theme.muted;
 const memberName = (memberId) => allMembers.find(m => String(m.id) === String(memberId))?.name || "Unknown";
 const memberAvatar = (memberId) => allMembers.find(m => String(m.id) === String(memberId))?.avatar || "";

 // Calendar helpers 
 const daysInMonth = (y, m) => new Date(y, m + 1, 0).getDate();
 const firstDayOfMonth=(y, m) => new Date(y, m, 1).getDay();

 const eventsForDate = (dateStr) => {
 let ev = events.filter(e => e.date === dateStr);
 if (filterMember !== "all") ev = ev.filter(e => String(e.memberId) === String(filterMember));
 return ev.sort((a, b) => (a.time || "").localeCompare(b.time || ""));
 };

 const eventsForMonth = () => {
 let ev = events.filter(e => {
 const d = new Date(e.date);
 return d.getFullYear() === calYear && d.getMonth() === calMonth;
 });
 if (filterMember !== "all") ev = ev.filter(e => String(e.memberId) === String(filterMember));
 return ev.sort((a, b) => a.date.localeCompare(b.date) || (a.time||"").localeCompare(b.time||""));
 };

 const upcomingEvents = () =>
 events.filter(e => e.date >= today)
 .sort((a, b) => a.date.localeCompare(b.date) || (a.time||"").localeCompare(b.time||""))
 .slice(0, 5);

 const prevMonth = () => { if (calMonth === 0) { setCalMonth(11); setCalYear(y => y-1); } else setCalMonth(m => m-1); };
 const nextMonth = () => { if (calMonth===11) { setCalMonth(0); setCalYear(y => y+1); } else setCalMonth(m => m+1); };

 const formatDate = (dateStr) => {
 if (!dateStr) return "";
 const [y, m, d] = dateStr.split("-");
 return `${MONTHS[parseInt(m)-1]} ${parseInt(d)}, ${y}`;
 };

 const formatTime = (t) => {
 if (!t) return "";
 const [h, min] = t.split(":");
 const hr = parseInt(h);
 return `${hr > 12 ? hr-12 : hr || 12}:${min} ${hr >= 12 ? "PM" : "AM"}`;
 };

 // CRUD data registry 
 const dataMap = { symptoms, meds, visits, growth, vaccines, kidVitals, kidLabs, milestones, feedings, diapers, kidSleep, kidAllergies, kidFirsts, feedingSessions, waterLog, nutritionLog, momMeds, momHealth, momVitals, momLabs, cycles, momAllergies, pumpSessions, milkInventory, events };
 const setMap = { symptoms:setSymptoms, meds:setMeds, visits:setVisits, growth:setGrowth, vaccines:setVaccines, kidVitals:setKidVitals, kidLabs:setKidLabs, milestones:setMilestones, feedings:setFeedings, diapers:setDiapers, kidSleep:setKidSleep, kidAllergies:setKidAllergies, kidFirsts:setKidFirsts, feedingSessions:setFeedingSessions, waterLog:setWaterLog, nutritionLog:setNutritionLog, momMeds:setMomMeds, momHealth:setMomHealth, momVitals:setMomVitals, momLabs:setMomLabs, cycles:setCycles, momAllergies:setMomAllergies, momVisits:setMomVisits, pumpSessions:setPumpSessions, milkInventory:setMilkInventory, events:setEvents };

 const openAdd = (type, fields, dataKey, kidScoped=false) => { setForm({}); setModal({ type, fields, dataKey, kidScoped, editing:false }); };
 const openEdit = (item, type, fields, dataKey, kidScoped=false) => { setForm({...item}); setModal({ type, fields, dataKey, kidScoped, editing:true, editId:item.id }); };

 const saveEntry = () => {
 const { dataKey, kidScoped, editing, editId } = modal;
 const setFn = setMap[dataKey], arr = dataMap[dataKey];
 if (editing) { setFn(arr.map(e => e.id===editId ? {...e,...form} : e)); }
 else {
 const base = kidScoped ? { id:Date.now(), kidId:selectedKid.id, ...form } : { id:Date.now(), ...form };
 if (dataKey==="meds"||dataKey==="momMeds") base.active=true;
 setFn([...arr, base]);
 }
 setModal(null); setForm({});
 };

 const deleteEntry = () => {
 const { dataKey, id } = confirmDelete;
 setMap[dataKey](dataMap[dataKey].filter(e => e.id!==id));
 setConfirmDelete(null); setEventDetail(null);
 };

 const quickAddWater = (cups) => setWaterLog([...waterLog, { id:Date.now(), date:today, cups, time:new Date().toTimeString().slice(0,5) }]);
 const addKid = () => {
 const age = newKid.dob ? new Date().getFullYear()-new Date(newKid.dob).getFullYear() : 0;
 setKids([...kids, { id:Date.now(), ...newKid, age }]);
 setShowAddKid(false); setNewKid({ name:"", dob:"", avatar:"", bloodType:"O+" });
 };
 const toggleChecklist = (cat, item) => { const key=`${cat}||${item}`; setChecklistDone(p=>({...p,[key]:!p[key]})); };

 // filtered per kid
 const kidSymptoms = symptoms.filter(s=>s.kidId===selectedKid.id);
 const kidMeds = meds.filter(m=>m.kidId===selectedKid.id);
 const kidVisits = visits.filter(v=>v.kidId===selectedKid.id);
 const kidGrowth = growth.filter(g=>g.kidId===selectedKid.id);
 const kidVaccineList = vaccines.filter(v=>v.kidId===selectedKid.id);
 const kidVitalsList = kidVitals.filter(v=>v.kidId===selectedKid.id);
 const kidLabsList = kidLabs.filter(l=>l.kidId===selectedKid.id);
 const kidMilestones = milestones.filter(m=>m.kidId===selectedKid.id);
 const kidFeedings = feedings.filter(f=>f.kidId===selectedKid.id);
 const kidDiapers = diapers.filter(d=>d.kidId===selectedKid.id);
 const kidSleepLog = kidSleep.filter(s=>s.kidId===selectedKid.id);
 const kidAllergyList = kidAllergies.filter(a=>a.kidId===selectedKid.id);
 const kidFirstsList = kidFirsts.filter(f=>f.kidId===selectedKid.id);

 // Styles 
 const c = {
 app: { background:theme.bg, minHeight:"100vh", fontFamily:"'Inter','Segoe UI',sans-serif", color:theme.text, display:"flex", flexDirection:"column" },
 header: { background:"#faf8f5", borderBottom:`1px solid ${theme.border}`, padding:"28px 24px 20px", display:"flex", flexDirection:"column", alignItems:"center", justifyContent:"center", position:"sticky", top:0, zIndex:100 },
 logo: { fontSize:52, fontWeight:400, letterSpacing:"0.01em", fontFamily:"'Cormorant Garamond',serif", fontStyle:"italic", color:"#1a1a1a", lineHeight:1.1, textAlign:"center" },
 tagline: { fontSize:10, color:"#8a8480", letterSpacing:"0.14em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif", textAlign:"center", marginTop:6 },
 mainTabBar: { display:"flex", background:"#faf8f5", borderBottom:`1px solid ${theme.border}`, padding:"0 20px", overflowX:"auto" },
 mainTab: (a)=>({ padding:"14px 20px", fontWeight:a?500:400, fontSize:11, letterSpacing:"0.1em", textTransform:"uppercase", color:a?theme.accent:theme.muted, background:"none", border:"none", borderBottom:`2px solid ${a?theme.accent:"transparent"}`, cursor:"pointer", transition:"all 0.2s", whiteSpace:"nowrap", fontFamily:"'Inter',sans-serif" }),
 kidBar: { background:"#faf8f5", borderBottom:`1px solid ${theme.border}`, padding:"10px 20px", display:"flex", gap:8, overflowX:"auto", alignItems:"center" },
 kidChip: (a)=>({ display:"flex", alignItems:"center", gap:8, padding:"8px 18px", borderRadius:999, background:a?theme.accent:"#ffffff", border:`1px solid ${a?theme.accent:theme.border}`, cursor:"pointer", whiteSpace:"nowrap", fontSize:14, fontWeight:400, fontStyle:"italic", fontFamily:"'Cormorant Garamond',serif", color:a?"#ffffff":theme.text, transition:"all 0.2s" }),
 addKidBtn: { padding:"7px 14px", borderRadius:999, border:`1px solid ${theme.border}`, background:"transparent", color:theme.muted, cursor:"pointer", fontSize:11, whiteSpace:"nowrap", letterSpacing:"0.06em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif" },
 nav: { display:"flex", gap:4, overflowX:"auto", padding:"10px 20px", background:"#faf8f5", borderBottom:`1px solid ${theme.border}` },
 navBtn: (a)=>({ padding:"7px 16px", borderRadius:999, background:a?theme.accent:"#ffffff", color:a?"#ffffff":theme.muted, border:`1px solid ${a?theme.accent:theme.border}`, cursor:"pointer", fontSize:11, fontWeight:a?500:400, letterSpacing:"0.04em", textTransform:"uppercase", whiteSpace:"nowrap", display:"flex", alignItems:"center", gap:4, transition:"all 0.2s", fontFamily:"'Inter',sans-serif" }),
 main: { flex:1, padding:24, maxWidth:960, margin:"0 auto", width:"100%", boxSizing:"border-box" },
 card: { background:"#ffffff", border:`1px solid ${theme.border}`, borderRadius:6, padding:20, marginBottom:12, boxShadow:"none" },
 sTitle: { fontSize:10, fontWeight:500, letterSpacing:"0.14em", textTransform:"uppercase", color:theme.muted, marginBottom:14, fontFamily:"'Inter',sans-serif" },
 statGrid: { display:"grid", gridTemplateColumns:"repeat(3,1fr)", gap:8, marginBottom:16 },
 stat: (col)=>({ background:`${col}0a`, border:`1px solid ${col}1a`, borderRadius:6, padding:"10px 12px", cursor:"pointer", transition:"all 0.15s" }),
 statNum: { fontSize:22, fontWeight:300, lineHeight:1, fontFamily:"'Inter',sans-serif", letterSpacing:"-0.02em" },
 statLabel: { fontSize:9, color:theme.muted, marginTop:4, letterSpacing:"0.06em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif" },
 row: { display:"flex", justifyContent:"space-between", alignItems:"center", padding:"13px 0", borderBottom:`1px solid ${theme.border}` },
 badge: (col)=>({ display:"inline-block", padding:"3px 10px", borderRadius:3, background:`${col}14`, color:col, fontSize:10, fontWeight:500, border:`1px solid ${col}33`, letterSpacing:"0.05em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif" }),
 btn: (col=theme.accent)=>({ padding:"10px 22px", borderRadius:4, background:col, color:"#fff", border:"none", cursor:"pointer", fontSize:11, fontWeight:500, letterSpacing:"0.06em", textTransform:"uppercase", boxShadow:"none", whiteSpace:"nowrap", fontFamily:"'Inter',sans-serif" }),
 ghostBtn: { padding:"10px 18px", borderRadius:4, background:"transparent", color:theme.accent, border:`1px solid ${theme.accent}`, cursor:"pointer", fontSize:11, fontWeight:500, letterSpacing:"0.06em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif" },
 smallBtn: (col=theme.accent)=>({ padding:"6px 14px", borderRadius:4, background:`${col}12`, color:col, border:`1px solid ${col}33`, cursor:"pointer", fontSize:11, fontWeight:500, letterSpacing:"0.04em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif" }),
 iconBtn: (col=theme.muted)=>({ background:"none", border:"none", cursor:"pointer", color:col, fontSize:16, padding:"4px 8px", borderRadius:8 }),
 input: { background:"#faf8f5", border:`1px solid ${theme.border}`, borderRadius:6, padding:"10px 14px", color:theme.text, fontSize:14, width:"100%", outline:"none", boxSizing:"border-box" },
 label: { fontSize:10, color:theme.muted, marginBottom:5, display:"block", fontWeight:500, letterSpacing:"0.08em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif" },
 overlay: { position:"fixed", inset:0, background:"rgba(20,18,16,0.55)", display:"flex", alignItems:"center", justifyContent:"center", zIndex:200, padding:24, backdropFilter:"blur(4px)" },
 modalBox: { background:"#ffffff", border:`1px solid ${theme.border}`, borderRadius:6, padding:28, width:"100%", maxWidth:480, boxShadow:"0 8px 32px rgba(0,0,0,0.1)", maxHeight:"90vh", overflowY:"auto" },
 tipCard: (col=theme.accent)=>({ background:"#fff", border:`1px solid ${theme.border}`, borderLeft:`4px solid ${col}`, borderRadius:6, padding:16, marginBottom:12, display:"flex", gap:14, alignItems:"flex-start" }),
 checkItem: { display:"flex", alignItems:"flex-start", gap:12, padding:"10px 0", borderBottom:`1px solid ${theme.border}`, cursor:"pointer" },
 checkBox: (done)=>({ width:22, height:22, borderRadius:6, border:`2px solid ${done?theme.green:theme.border}`, background:done?theme.green:"transparent", flexShrink:0, display:"flex", alignItems:"center", justifyContent:"center", fontSize:12, color:"#fff", marginTop:1 }),
 };

 // Shared components 
 // Components moved outside App for stable identity (fixes keyboard dismiss) 

 const VitalsCard = ({ vital, dataKey, fields, kidScoped }) => (
 <EntryCard item={vital} dataKey={dataKey} label={`Vitals ${vital.date}`} fields={fields} kidScoped={kidScoped} openEdit={openEdit} setConfirmDelete={setConfirmDelete} c={c}>
 <div style={{ fontSize:13, color:theme.muted, marginBottom:12 }}>{vital.date}{vital.notes?` . ${vital.notes}`:""}</div>
 <div style={{ display:"flex", flexWrap:"wrap", gap:16 }}>
 {vital.temp && <div><div style={{ fontSize:22, fontWeight:500, color:theme.coral }}>{vital.temp} degreesF</div><div style={{ fontSize:11, color:theme.muted }}>Temp</div></div>}
 {vital.hr && <div><div style={{ fontSize:22, fontWeight:500, color:theme.accent }}>{vital.hr} bpm</div><div style={{ fontSize:11, color:theme.muted }}>HR</div></div>}
 {vital.bp && <div><div style={{ fontSize:22, fontWeight:500, color:theme.purple }}>{vital.bp}</div><div style={{ fontSize:11, color:theme.muted }}>BP</div></div>}
 {vital.rr && <div><div style={{ fontSize:22, fontWeight:500, color:theme.blue }}>{vital.rr}</div><div style={{ fontSize:11, color:theme.muted }}>RR</div></div>}
 {vital.o2 && <div><div style={{ fontSize:22, fontWeight:500, color:theme.teal }}>{vital.o2}%</div><div style={{ fontSize:11, color:theme.muted }}>O2</div></div>}
 {vital.weight && <div><div style={{ fontSize:22, fontWeight:500, color:theme.green }}>{vital.weight} lbs</div><div style={{ fontSize:11, color:theme.muted }}>Weight</div></div>}
 </div>
 </EntryCard>
 );

 const LabCard = ({ lab, dataKey, fields, kidScoped }) => (
 <EntryCard item={lab} dataKey={dataKey} label={lab.test} fields={fields} kidScoped={kidScoped} openEdit={openEdit} setConfirmDelete={setConfirmDelete} c={c}>
 <div style={{ display:"flex", justifyContent:"space-between", marginBottom:6 }}>
 <div style={{ fontWeight:500 }}> {lab.test}</div>
 <span style={c.badge(theme.blue)}>{lab.result} {lab.unit}</span>
 </div>
 <div style={{ fontSize:13, color:theme.muted }}>{lab.date} . Normal: {lab.normal}</div>
 {lab.notes && <div style={{ fontSize:13, marginTop:6 }}>{lab.notes}</div>}
 </EntryCard>
 );

 // Field definitions 
 const memberOptions = allMembers.map(m => m.name);
 const memberIdFromOption = (opt) => { const m = allMembers.find(m => m.name === opt); return m ? m.id : "mom"; };
 const memberOptionFromId = (id) => { const m = allMembers.find(m => String(m.id) === String(id)); return m ? m.name : ""; };

 const eventFields = [
 { label:"For", field:"_memberLabel", options: memberOptions },
 { label:"Event Title", field:"title" },
 { label:"Date", field:"date", type:"date" },
 { label:"Time", field:"time", type:"time" },
 { label:"Type", field:"type", options: EVENT_TYPES },
 { label:"Location / Doctor", field:"location" },
 { label:"Notes", field:"notes" },
 ];

 const saveEvent = () => {
 const memberId = memberIdFromOption(form._memberLabel) ?? form.memberId;
 const entry = { id: modal?.editing ? modal.editId : Date.now(), memberId, title:form.title, date:form.date, time:form.time, type:form.type, location:form.location, notes:form.notes };
 if (modal?.editing) setEvents(events.map(e => e.id===modal.editId ? entry : e));
 else setEvents([...events, entry]);
 setModal(null); setForm({});
 };

 const openAddEvent = (prefillDate=null) => {
 setForm(prefillDate ? { date: prefillDate } : {});
 setModal({ type:"event", fields: eventFields, dataKey:"events", editing:false, isEvent:true });
 };

 const openEditEvent = (ev) => {
 setForm({ ...ev, _memberLabel: memberOptionFromId(ev.memberId) });
 setModal({ type:"event", fields: eventFields, dataKey:"events", editing:true, editId:ev.id, isEvent:true });
 };

 const F = {
 symptom: [{ label:"Date", field:"date", type:"date" },{ label:"Symptom", field:"symptom" },{ label:"Severity", field:"severity", options:["Mild","Moderate","Severe"] },{ label:"Notes", field:"notes" }],
 med: [{ label:"Medication Name", field:"name" },{ label:"Dose", field:"dose" },{ label:"Frequency", field:"freq" },{ label:"Start Date", field:"startDate", type:"date" }],
 visit: [{ label:"Date", field:"date", type:"date" },{ label:"Doctor", field:"doctor" },{ label:"Reason for Visit", field:"reason" },{ label:"Notes", field:"notes" }],
 growth: [{ label:"Date", field:"date", type:"date" },{ label:"Height (cm)", field:"height", type:"number" },{ label:"Weight (kg)", field:"weight", type:"number" },{ label:"Head Circumference (cm)", field:"headCirc", type:"number" }],
 vaccine: [{ label:"Vaccine / Medication Name", field:"name" },{ label:"Date Given", field:"date", type:"date" },{ label:"Given By (clinic/doctor)", field:"doctor" },{ label:"Lot Number (optional)", field:"lot" },{ label:"Notes", field:"notes" }],
 kidVital: [{ label:"Date", field:"date", type:"date" },{ label:"Temp ( degreesF)", field:"temp", type:"number" },{ label:"Heart Rate (bpm)", field:"hr", type:"number" },{ label:"Resp Rate", field:"rr", type:"number" },{ label:"Blood Pressure (e.g. 90/60)", field:"bp" },{ label:"O2 Sat (%)", field:"o2", type:"number" },{ label:"Notes", field:"notes" }],
 kidLab: [{ label:"Date", field:"date", type:"date" },{ label:"Test Name", field:"test" },{ label:"Result", field:"result" },{ label:"Unit", field:"unit" },{ label:"Normal Range", field:"normal" },{ label:"Notes", field:"notes" }],
 milestone: [{ label:"Age Group", field:"age", options:Object.keys(milestoneData) },{ label:"Category", field:"category", options:[" Social & Emotional"," Language & Communication"," Cognitive"," Physical & Movement"] },{ label:"Milestone", field:"milestone" },{ label:"Date Achieved", field:"date", type:"date" },{ label:"Notes", field:"notes" }],
 feeding: [{ label:"Date", field:"date", type:"date" },{ label:"Time", field:"time", type:"time" },{ label:"Type", field:"type", options:["Breast","Bottle","Formula","Solids"] },{ label:"Amount", field:"amount" },{ label:"Notes", field:"notes" }],
 diaper: [{ label:"Date", field:"date", type:"date" },{ label:"Time", field:"time", type:"time" },{ label:"Type", field:"type", options:["Wet","Dirty","Both","Dry"] },{ label:"Notes", field:"notes" }],
 kidSleep: [{ label:"Date", field:"date", type:"date" },{ label:"Type", field:"type", options:["Nap","Nighttime Sleep"] },{ label:"Start Time", field:"start", type:"time" },{ label:"End Time", field:"end", type:"time" },{ label:"Duration (minutes)", field:"duration", type:"number" },{ label:"Notes", field:"notes" }],
 momFeeding:[{ label:"Date", field:"date", type:"date" },{ label:"Time", field:"time", type:"time" },{ label:"Feeding Type", field:"type", options:["Breastfeed","Formula Bottle","Breast Milk Bottle","Combination"] },{ label:"Side (if breastfeeding)", field:"side", options:["Left","Right","Both","N/A"] },{ label:"Formula Brand (if formula)", field:"formulaBrand" },{ label:"Amount in oz (if bottle)", field:"oz", type:"number" },{ label:"Duration (mins)", field:"duration", type:"number" },{ label:"Notes", field:"notes" }],
 water: [{ label:"Cups", field:"cups", type:"number" },{ label:"Time", field:"time", type:"time" }],
 nutrition: [{ label:"Meal", field:"meal", options:["Breakfast","Lunch","Dinner","Snack"] },{ label:"Foods Eaten", field:"foods" },{ label:"Protein?", field:"protein", options:["Yes","No"] },{ label:"Iron-rich?", field:"iron", options:["Yes","No"] },{ label:"Calcium?", field:"calcium", options:["Yes","No"] },{ label:"Notes", field:"notes" }],
 momMed: [{ label:"Medication Name", field:"name" },{ label:"Dose", field:"dose" },{ label:"Frequency", field:"freq" },{ label:"Start Date", field:"startDate", type:"date" }],
 momHealth: [{ label:"Mood", field:"mood", options:["Great","Good","Okay","Struggling"] },{ label:"Sleep (hours)", field:"sleep", type:"number" },{ label:"Pain Level (0-10)", field:"painLevel", type:"number" },{ label:"Notes", field:"notes" }],
 momVital: [{ label:"Blood Pressure", field:"bp" },{ label:"Heart Rate (bpm)", field:"hr", type:"number" },{ label:"Temperature ( degreesF)", field:"temp", type:"number" },{ label:"Weight (lbs)", field:"weight", type:"number" },{ label:"Notes", field:"notes" }],
 momLab: [{ label:"Date", field:"date", type:"date" },{ label:"Test Name", field:"test" },{ label:"Result", field:"result" },{ label:"Unit", field:"unit" },{ label:"Normal Range", field:"normal" },{ label:"Notes", field:"notes" }],
 cycle: [{ label:"Start Date", field:"startDate", type:"date" },{ label:"End Date", field:"endDate", type:"date" },{ label:"Flow", field:"flow", options:["Light","Medium","Heavy"] },{ label:"Symptoms", field:"symptoms" },{ label:"Notes", field:"notes" }],
 kidAllergy:[{ label:"Allergen", field:"allergen" },{ label:"Category", field:"category", options:["Food","Medication","Environmental","Insect/Sting","Contact/Skin","Pet","Other"] },{ label:"Severity", field:"severity", options:["Mild","Moderate","Severe -- Anaphylaxis Risk"] },{ label:"Reaction / Symptoms", field:"reaction" },{ label:"Date Diagnosed", field:"diagnosed", type:"date" },{ label:"EpiPen Prescribed?", field:"epiPen", options:["Yes","No"] },{ label:"Action Plan", field:"actionPlan" },{ label:"Notes", field:"notes" }],
 momAllergy: [{ label:"Allergen", field:"allergen" },{ label:"Category", field:"category", options:["Food","Medication","Environmental","Insect/Sting","Contact/Skin","Pet","Latex","Other"] },{ label:"Severity", field:"severity", options:["Mild","Moderate","Severe -- Anaphylaxis Risk"] },{ label:"Reaction / Symptoms", field:"reaction" },{ label:"Date Diagnosed", field:"diagnosed", type:"date" },{ label:"EpiPen Prescribed?", field:"epiPen", options:["Yes","No"] },{ label:"Action Plan", field:"actionPlan" },{ label:"Notes", field:"notes" }],
 pumpSession:[{ label:"Date", field:"date", type:"date" },{ label:"Time", field:"time", type:"time" },{ label:"Duration (mins)", field:"duration", type:"number" },{ label:"Left Side (oz)", field:"leftOz", type:"number" },{ label:"Right Side (oz)", field:"rightOz", type:"number" },{ label:"Total oz", field:"totalOz", type:"number" },{ label:"Storage", field:"stored", options:["Fridge","Freezer","Used Fresh","Donated"] },{ label:"Bag/Container Label", field:"bagLabel" },{ label:"Notes", field:"notes" }],
 milkEntry: [{ label:"oz Amount", field:"oz", type:"number" },{ label:"Storage", field:"stored", options:["Fridge","Freezer"] },{ label:"Date Pumped", field:"pumped", type:"date" },{ label:"Expiry Date", field:"expires", type:"date" },{ label:"Label", field:"label" }],
 first: [{ label:"What was the First? ", field:"title" },{ label:"Category", field:"category", options:["Movement","Feeding","Communication","Social","Sleep","Health & Body","Experiences","Personality","Other"] },{ label:"Date", field:"date", type:"date" },{ label:"Age at time", field:"ageAtTime" },{ label:"Who was there?", field:"witnesses" },{ label:"Describe the moment ", field:"story" },{ label:"How did YOU feel?", field:"momFeeling" }],
 };

 const kidNavItems = [
 { id:"dashboard",  icon:"", label:"Dashboard"   },
 { id:"kidTrends",  icon:"", label:"Trends"       },
 { id:"symptoms",   icon:"", label:"Symptoms"     },
 { id:"medications",icon:"", label:"Meds"         },
 { id:"visits",     icon:"", label:"Visits"       },
 { id:"growth",     icon:"", label:"Growth"       },
 { id:"vaccines",   icon:"", label:"Vaccines"     },
 { id:"vitals",     icon:"", label:"Vitals & Labs"},
 { id:"allergies",  icon:"", label:"Allergies"    },
 { id:"milestones", icon:"", label:"Milestones"   },
 ...(selectedKid.age < 5 ? [{ id:"firsts", icon:"", label:"Firsts" }] : []),
 { id:"infantLog",  icon:"", label:"Infant Log"   },
 { id:"kidSleepTab",icon:"", label:"Sleep"        },
 { id:"tips",       icon:"", label:"Nurse Tips"   },
 { id:"kidReports", icon:"", label:"Reports"      },
 ];
 const momNavItems = [
 { id:"momDashboard", icon:"", label:"Dashboard"   },
 { id:"momTrends",    icon:"", label:"Trends"       },
 { id:"feeding",      icon:"", label:"Feeding"      },
 { id:"pumping",      icon:"", label:"Pumping"      },
 { id:"hydration",    icon:"", label:"Hydration"    },
 { id:"nutrition",    icon:"", label:"Nutrition"    },
 { id:"cycle",        icon:"", label:"Cycle"        },
 { id:"momVitalsTab", icon:"", label:"Vitals & Labs"},
 { id:"momMeds",      icon:"", label:"My Meds"      },
 { id:"momAllergies", icon:"", label:"Allergies"    },
 { id:"momVisits",    icon:"", label:"My Visits"    },
 { id:"momHealthTab", icon:"", label:"My Health"    },
 { id:"postpartum",   icon:"", label:"Postpartum"   },
 { id:"reminders",    icon:"", label:"Reminders"    },
 { id:"momTips",      icon:"", label:"Mom Tips"     },
 { id:"reports",      icon:"", label:"Reports"      },
 ];

 // Event Detail Panel 
 const EventDetailPanel = () => {
 if (!eventDetail) return null;
 const ev = eventDetail;
 const col = memberColor(ev.memberId);
 const name = memberName(ev.memberId);
 const ava = memberAvatar(ev.memberId);
 return (
 <div style={c.overlay} onClick={()=>setEventDetail(null)}>
 <div style={{ ...c.modalBox, maxWidth:420 }} onClick={e=>e.stopPropagation()}>
 <div style={{ height:8, borderRadius:"16px 16px 0 0", background:col, margin:"-28px -28px 20px", minWidth:"100%" }} />
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"flex-start", marginBottom:16 }}>
 <div>
 <div style={{ fontSize:22, marginBottom:4 }}>{typeIcon(ev.type)}</div>
 <div style={{ fontWeight:500, fontSize:18 }}>{ev.title}</div>
 <div style={{ fontSize:13, color:theme.muted, marginTop:2 }}>{ev.type}</div>
 </div>
 <button onClick={()=>setEventDetail(null)} style={{ background:"none", border:"none", color:theme.muted, cursor:"pointer", fontSize:20, marginTop:-4 }}></button>
 </div>
 <div style={{ display:"flex", gap:8, marginBottom:16, flexWrap:"wrap" }}>
 <span style={{ ...c.badge(col), fontSize:13 }}>{ava} {name}</span>
 {ev.date && <span style={c.badge(theme.blue)}>{formatDate(ev.date)}</span>}
 {ev.time && <span style={c.badge(theme.purple)}>{formatTime(ev.time)}</span>}
 </div>
 {ev.location && <div style={{ fontSize:14, color:theme.text, marginBottom:8 }}> {ev.location}</div>}
 {ev.notes && <div style={{ fontSize:14, color:theme.muted, marginBottom:16 }}> {ev.notes}</div>}
 <div style={{ display:"flex", gap:10 }}>
 <button style={c.btn(theme.blue)} onClick={()=>{ setEventDetail(null); openEditEvent(ev); }}> Edit</button>
 <button style={c.btn(theme.coral)} onClick={()=>{ setConfirmDelete({ dataKey:"events", id:ev.id, label:ev.title }); }}> Delete</button>
 </div>
 </div>
 </div>
 );
 };

 // CALENDAR VIEW 
 const CalendarView = () => {
 const firstDay = firstDayOfMonth(calYear, calMonth);
 const totalDays = daysInMonth(calYear, calMonth);
 const cells = [];
 for (let i=0; i<firstDay; i++) cells.push(null);
 for (let d=1; d<=totalDays; d++) cells.push(d);

 return (
 <div>
 {/* Month nav */}
 <div style={{ display:"flex", alignItems:"center", justifyContent:"space-between", marginBottom:12 }}>
 <button style={c.smallBtn()} onClick={prevMonth}>â†</button>
 <div style={{ fontWeight:400, fontSize:22, fontFamily:"'Cormorant Garamond',serif", fontStyle:"italic" }}>{MONTHS[calMonth]} {calYear}</div>
 <button style={c.smallBtn()} onClick={nextMonth}>â†’</button>
 </div>

 {/* Day headers */}
 <div style={{ display:"grid", gridTemplateColumns:"repeat(7,1fr)", gap:2, marginBottom:2 }}>
 {DAYS.map(d => <div key={d} style={{ textAlign:"center", fontSize:10, fontWeight:500, color:theme.muted, padding:"3px 0", letterSpacing:"0.04em", fontFamily:"'Inter',sans-serif" }}>{d}</div>)}
 </div>

 {/* Calendar grid */}
 <div style={{ display:"grid", gridTemplateColumns:"repeat(7,1fr)", gap:2 }}>
 {cells.map((day, i) => {
 if (!day) return <div key={`empty-${i}`} style={{ height:64, background:"transparent" }} />;
 const dateStr = `${calYear}-${String(calMonth+1).padStart(2,"0")}-${String(day).padStart(2,"0")}`;
 const dayEvents = eventsForDate(dateStr);
 const isToday = dateStr === today;
 const isSelected = dateStr === selectedDate;
 const visibleEvents = dayEvents.slice(0, 3);
 const extra = dayEvents.length - visibleEvents.length;
 return (
 <div key={dateStr} onClick={()=>setSelectedDate(isSelected ? null : dateStr)}
 style={{ height:64, overflow:"hidden", background: isSelected?`${theme.accent}10`: isToday?`${theme.yellow}10`:"#ffffff", border:`1px solid ${isSelected?theme.accent:isToday?theme.yellow:theme.border}`, borderRadius:4, padding:"4px 3px", cursor:"pointer", transition:"all 0.15s", boxSizing:"border-box" }}>
 <div style={{ fontSize:11, fontWeight: isToday||isSelected ? 500 : 400, color: isToday?theme.yellow: isSelected?theme.accent:theme.muted, textAlign:"center", marginBottom:2, lineHeight:1.2, fontFamily:"'Inter',sans-serif" }}>{day}</div>
 <div style={{ display:"flex", flexDirection:"column", gap:1 }}>
 {visibleEvents.map(ev => (
 <div key={ev.id} onClick={e=>{ e.stopPropagation(); setEventDetail(ev); }}
 style={{ background:memberColor(ev.memberId), borderRadius:2, padding:"1px 3px", fontSize:8, color:"#fff", overflow:"hidden", whiteSpace:"nowrap", textOverflow:"ellipsis", cursor:"pointer", lineHeight:1.5, fontFamily:"'Inter',sans-serif" }}>
 {ev.title}
 </div>
 ))}
 {extra > 0 && (
 <div style={{ fontSize:8, color:theme.muted, textAlign:"center", lineHeight:1.4, fontFamily:"'Inter',sans-serif" }}>+{extra} more</div>
 )}
 </div>
 </div>
 );
 })}
 </div>

 {/* Selected day events */}
 {selectedDate && (
 <div style={{ ...c.card, marginTop:20 }}>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:12 }}>
 <div style={{ fontWeight:500, fontSize:16 }}> {formatDate(selectedDate)}</div>
 <button style={c.btn()} onClick={()=>openAddEvent(selectedDate)}>Add Event</button>
 </div>
 {eventsForDate(selectedDate).length===0
 ? <div style={{ color:theme.muted, fontSize:14 }}>No events -- tap + to add one!</div>
 : eventsForDate(selectedDate).map(ev => (
 <div key={ev.id} onClick={()=>setEventDetail(ev)}
 style={{ display:"flex", alignItems:"center", gap:12, padding:"10px 0", borderBottom:`1px solid ${theme.border}`, cursor:"pointer" }}>
 <div style={{ width:4, height:40, borderRadius:999, background:memberColor(ev.memberId), flexShrink:0 }} />
 <div style={{ flex:1 }}>
 <div style={{ fontWeight:500 }}>{typeIcon(ev.type)} {ev.title}</div>
 <div style={{ fontSize:12, color:theme.muted }}>{formatTime(ev.time)}{ev.location?` . ${ev.location}`:""}</div>
 </div>
 <span style={{ ...c.badge(memberColor(ev.memberId)), fontSize:11 }}>{memberAvatar(ev.memberId)}</span>
 </div>
 ))
 }
 </div>
 )}
 </div>
 );
 };

 // LIST VIEW 
 const ListView = () => {
 const monthEvents = eventsForMonth();
 const grouped = {};
 monthEvents.forEach(ev => { if (!grouped[ev.date]) grouped[ev.date]=[]; grouped[ev.date].push(ev); });
 return (
 <div>
 {Object.keys(grouped).length===0 && <div style={{ color:theme.muted }}>No events this month.</div>}
 {Object.entries(grouped).map(([date, evs]) => (
 <div key={date} style={{ marginBottom:16 }}>
 <div style={{ fontSize:12, fontWeight:500, color:theme.muted, textTransform:"uppercase", letterSpacing:"0.08em", marginBottom:8 }}>{formatDate(date)}</div>
 {evs.map(ev => (
 <div key={ev.id} onClick={()=>setEventDetail(ev)}
 style={{ ...c.card, marginBottom:8, cursor:"pointer", borderLeft:`4px solid ${memberColor(ev.memberId)}`, padding:"14px 16px" }}>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center" }}>
 <div>
 <div style={{ fontWeight:500 }}>{typeIcon(ev.type)} {ev.title}</div>
 <div style={{ fontSize:12, color:theme.muted, marginTop:2 }}>{formatTime(ev.time)}{ev.location?` . ${ev.location}`:""}</div>
 </div>
 <span style={c.badge(memberColor(ev.memberId))}>{memberAvatar(ev.memberId)} {memberName(ev.memberId)}</span>
 </div>
 </div>
 ))}
 </div>
 ))}
 </div>
 );
 };

 return (
 <div style={c.app}>
 {/* Header */}
 <div style={c.header}>
 <div style={c.logo}>MamaOnTrack</div>
 <div style={c.tagline}>Health tracking built by a nurse mom, for every mom.</div>
 </div>

 {/* Main tabs */}
 <div style={c.mainTabBar}>
 <button style={c.mainTab(mainTab==="calendar")} onClick={()=>setMainTab("calendar")}>Family Calendar</button>
 <button style={c.mainTab(mainTab==="kids")}     onClick={()=>setMainTab("kids")}>My Kids</button>
 <button style={c.mainTab(mainTab==="mom")}      onClick={()=>setMainTab("mom")}>Mama</button>
 <button style={c.mainTab(mainTab==="family")}   onClick={()=>setMainTab("family")}>Family Access</button>
 <button style={c.mainTab(mainTab==="privacy")}  onClick={()=>setMainTab("privacy")}>Privacy</button>
 </div>

 {/* FAMILY CALENDAR */}
 {mainTab==="calendar" && (
 <div style={c.main}>
 <DailyMotivation />
 {/* Color legend */}
 <div style={{ ...c.card, marginBottom:16 }}>
 <div style={c.sTitle}>Family Color Key</div>
 <div style={{ display:"grid", gridTemplateColumns:"repeat(3,1fr)", gap:8 }}>
 {allMembers.map(m => (
 <div key={m.id} style={{ display:"flex", alignItems:"center", gap:8, padding:"8px 12px", borderRadius:3, background:`${m.color}10`, border:`1px solid ${m.color}28` }}>
 <div style={{ width:8, height:8, borderRadius:"50%", background:m.color, flexShrink:0 }} />
 <span style={{ fontSize:14, fontWeight:400, fontStyle:"italic", fontFamily:"'Cormorant Garamond',serif", color:m.color, overflow:"hidden", textOverflow:"ellipsis", whiteSpace:"nowrap" }}>{m.name}</span>
 </div>
 ))}
 </div>
 </div>

 {/* Upcoming strip */}
 <div style={{ ...c.card, marginBottom:16, background:"linear-gradient(135deg,#faf8f5,#f5f0ea)" }}>
 <div style={c.sTitle}>Coming Up Next</div>
 {upcomingEvents().length===0
 ? <div style={{ color:theme.muted, fontSize:14 }}>No upcoming events -- add some!</div>
 : upcomingEvents().map(ev => (
 <div key={ev.id} onClick={()=>setEventDetail(ev)}
 style={{ display:"flex", alignItems:"center", gap:10, padding:"8px 0", borderBottom:`1px solid ${theme.border}`, cursor:"pointer" }}>
 <div style={{ width:4, height:36, borderRadius:999, background:memberColor(ev.memberId), flexShrink:0 }} />
 <div style={{ flex:1 }}>
 <div style={{ fontWeight:500, fontSize:14 }}>{typeIcon(ev.type)} {ev.title}</div>
 <div style={{ fontSize:12, color:theme.muted }}>{formatDate(ev.date)}{ev.time?` . ${formatTime(ev.time)}`:""}</div>
 </div>
 <span style={{ ...c.badge(memberColor(ev.memberId)), fontSize:11 }}>{memberAvatar(ev.memberId)}</span>
 </div>
 ))
 }
 </div>

 {/* Controls */}
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:16, flexWrap:"wrap", gap:10 }}>
 <div style={{ display:"flex", gap:6, flexWrap:"wrap" }}>
 <button style={c.smallBtn(calView==="month"?theme.accent:theme.muted)} onClick={()=>setCalView("month")}> Month</button>
 <button style={c.smallBtn(calView==="list" ?theme.accent:theme.muted)} onClick={()=>setCalView("list")}> List</button>
 </div>
 <div style={{ display:"flex", gap:6, flexWrap:"wrap", alignItems:"center" }}>
 <span style={{ fontSize:12, color:theme.muted }}>Filter:</span>
 <select style={{ ...c.input, width:"auto", padding:"6px 12px", fontSize:13 }}
 value={filterMember} onChange={e=>setFilterMember(e.target.value)}>
 <option value="all"> Everyone</option>
 {allMembers.map(m=><option key={m.id} value={String(m.id)}>{m.avatar} {m.name}</option>)}
 </select>
 <button style={c.btn()} onClick={()=>openAddEvent()}>Add Event</button>
 </div>
 </div>

 {calView==="month" ? <CalendarView /> : <ListView />}
 </div>
 )}

 {/* KIDS */}
 {mainTab==="kids" && (<>
 <div style={c.kidBar}>
 {kids.map(k=>(
 <div key={k.id} style={c.kidChip(selectedKid.id===k.id)} onClick={()=>setSelectedKid(k)}>
 <span>{k.avatar}</span><span style={{ fontFamily:"'Cormorant Garamond',serif", fontStyle:"italic", fontSize:15 }}>{k.name}</span><span style={{ color:theme.muted, fontSize:11, letterSpacing:"0.04em" }}>Age {k.age}</span>
 </div>
 ))}
 <button style={c.addKidBtn} onClick={()=>setShowAddKid(true)}>+ Add Child</button>
 </div>
 <div style={{ background:"#faf8f5", borderBottom:`1px solid ${theme.border}`, padding:"10px 20px" }}>
 {/* Always visible: Dashboard + Trends + Reports */}
 <div style={{ display:"flex", gap:4, marginBottom:8, justifyContent:"center" }}>
 <button style={c.navBtn(view==="dashboard")} onClick={()=>setView("dashboard")}>Dashboard</button>
 <button style={c.navBtn(view==="kidTrends")} onClick={()=>setView("kidTrends")}>Trends</button>
 </div>
 {/* Grouped collapsible sections */}
 {[
 { label:"Health Records", tabs:[{id:"symptoms",label:"Symptoms"},{id:"medications",label:"Meds"},{id:"visits",label:"Visits"},{id:"vitals",label:"Vitals & Labs"},{id:"allergies",label:"Allergies"}] },
 { label:"Growth & Development", tabs:[{id:"growth",label:"Growth"},{id:"vaccines",label:"Vaccines"},{id:"milestones",label:"Milestones"},...(selectedKid.age < 5?[{id:"firsts",label:"Firsts"}]:[])] },
 { label:"Daily Tracking", tabs:[...((selectedKid.age*12 < 36)?[{id:"infantLog",label:"Infant Log"}]:[]),{id:"kidSleepTab",label:"Sleep"}] },
 { label:"Resources", tabs:[{id:"tips",label:"Nurse Tips"},{id:"kidReports",label:"Reports"}] },
 ].map(group=>{
 const isActive = group.tabs.some(t=>t.id===view);
 return (
 <details key={group.label} open={isActive} style={{ marginBottom:4 }}>
 <summary style={{ fontSize:10, fontWeight:500, letterSpacing:"0.1em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif", color:isActive?theme.accent:theme.muted, cursor:"pointer", padding:"4px 0", listStyle:"none", display:"flex", alignItems:"center", justifyContent:"center", gap:6, textAlign:"center" }}>
 {group.label}
 <span style={{ fontSize:10, color:theme.muted }}>{isActive?"â–²":"â–¼"}</span>
 </summary>
 <div style={{ display:"flex", gap:4, flexWrap:"wrap", paddingTop:6, justifyContent:"center" }}>
 {group.tabs.map(t=>(
 <button key={t.id} style={c.navBtn(view===t.id)} onClick={()=>setView(t.id)}>{t.label}</button>
 ))}
 </div>
 </details>
 );
 })}
 </div>
 <div style={c.main}>
 {view==="dashboard" && <>
 <div style={{ marginBottom:24 }}>
 <div style={{ fontSize:44, fontWeight:400, fontFamily:"'Cormorant Garamond',serif", fontStyle:"italic" }}>{selectedKid.name}</div>
 <div style={{ color:theme.muted, fontSize:14 }}>Age {selectedKid.age} . Blood Type {selectedKid.bloodType} . DOB {selectedKid.dob}</div>
 </div>
 <div style={c.statGrid}>
 <div style={c.stat(theme.coral)} onClick={()=>setView("symptoms")}><div style={{ ...c.statNum, color:theme.coral }}>{kidSymptoms.length}</div><div style={c.statLabel}>Symptoms</div></div>
 <div style={c.stat(theme.green)} onClick={()=>setView("medications")}><div style={{ ...c.statNum, color:theme.green }}>{kidMeds.filter(m=>m.active).length}</div><div style={c.statLabel}>Active Meds</div></div>
 <div style={c.stat(theme.accent)} onClick={()=>setView("visits")}><div style={{ ...c.statNum, color:theme.accent }}>{kidVisits.length}</div><div style={c.statLabel}>Visits</div></div>
 <div style={c.stat(theme.purple)} onClick={()=>setView("vaccines")}><div style={{ ...c.statNum, color:theme.purple }}>{kidVaccineList.length}</div><div style={c.statLabel}>Vaccines</div></div>
 <div style={c.stat(theme.teal)} onClick={()=>setView("milestones")}><div style={{ ...c.statNum, color:theme.teal }}>{kidMilestones.length}</div><div style={c.statLabel}>Milestones</div></div>
 <div style={c.stat(theme.orange)} onClick={()=>setView("kidSleepTab")}><div style={{ ...c.statNum, color:theme.orange }}>{kidSleepLog.length}</div><div style={c.statLabel}>Sleep Logs</div></div>
 </div>
 <div style={c.card}>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:14 }}>
 <div style={c.sTitle}>{selectedKid.name}&#39;s Schedule</div>
 <button style={{ background:"none", border:"none", color:theme.accent, cursor:"pointer", fontSize:11, letterSpacing:"0.06em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif" }} onClick={()=>setMainTab("calendar")}>View All â†’</button>
 </div>
 {events.filter(e=>String(e.memberId)===String(selectedKid.id)&&e.date>=today).slice(0,5).length===0 ? (
 <div style={{ color:theme.muted, fontSize:13, fontFamily:"'Inter',sans-serif" }}>
 No upcoming appointments. <span style={{ color:theme.accent, cursor:"pointer" }} onClick={()=>setMainTab("calendar")}>Add one â†’</span>
 </div>
 ) : (
 <div>
 {events.filter(e=>String(e.memberId)===String(selectedKid.id)&&e.date>=today).sort((a,b)=>a.date.localeCompare(b.date)).slice(0,5).map((ev,i,arr) => (
 <div key={ev.id} style={{ display:"flex", gap:12, padding:"10px 0", borderBottom:i<arr.length-1?`1px solid ${theme.border}`:"none", alignItems:"center" }}>
 <div style={{ width:40, flexShrink:0, textAlign:"center" }}>
 <div style={{ fontSize:18, fontWeight:300, fontFamily:"'Inter',sans-serif", color:theme.accent, lineHeight:1 }}>{ev.date.slice(8)}</div>
 <div style={{ fontSize:9, color:theme.muted, textTransform:"uppercase", letterSpacing:"0.08em", fontFamily:"'Inter',sans-serif" }}>{["Jan","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov","Dec"][parseInt(ev.date.slice(5,7))-1]}</div>
 </div>
 <div style={{ width:3, height:36, borderRadius:999, background:theme.accent, flexShrink:0 }} />
 <div style={{ flex:1 }}>
 <div style={{ fontSize:13, fontFamily:"'Inter',sans-serif", color:theme.text }}>{ev.title}</div>
 <div style={{ fontSize:11, color:theme.muted, marginTop:2 }}>{ev.time ? formatTime(ev.time) : ""}{ev.location ? " . "+ev.location : ""}</div>
 </div>
 </div>
 ))}
 </div>
 )}
 </div>
 {/* Firsts preview -- only for under 5 */}
 {selectedKid.age < 5 && (
 <div style={{ ...c.card, background:"linear-gradient(135deg,#f5f0ea,#ede8e0)", border:"none", cursor:"pointer" }} onClick={()=>setView("firsts")}>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:10 }}>
 <div style={{ fontWeight:500, fontSize:15 }}>{selectedKid.name}'s Firsts</div>
 <span style={c.badge(theme.accent)}>{kidFirstsList.length} logged â†’</span>
 </div>
 {kidFirstsList.length === 0 ? (
 <div style={{ fontSize:13, color:theme.muted }}>No firsts logged yet -- tap to start capturing precious moments! </div>
 ) : (
 <div style={{ fontSize:14, color:theme.text, fontStyle:"italic", lineHeight:1.7 }}>
 Most recent: <span style={{fontWeight:500}}>{kidFirstsList.sort((a,b)=>new Date(b.date)-new Date(a.date))[0]?.title}</span> on {kidFirstsList.sort((a,b)=>new Date(b.date)-new Date(a.date))[0]?.date}
 </div>
 )}
 </div>
 )}
 <div style={c.card}>
 <div style={c.sTitle}>Nurse Tip of the Day</div>
 <div style={{ display:"flex", gap:14 }}><span style={{ fontSize:28 }}>{nurseTips[new Date().getDate()%nurseTips.length].icon}</span><p style={{ margin:0, lineHeight:1.7 }}>{nurseTips[new Date().getDate()%nurseTips.length].tip}</p></div>
 </div>
 </>}

 {view==="kidTrends" && <>
 <h2 style={{ margin:"0 0 16px", fontWeight:400, fontFamily:"'Cormorant Garamond',serif", fontStyle:"italic", fontSize:30 }}>{selectedKid.name}'s Trends</h2>
 <InfoBanner gradient="#faf8f5">Patterns over time help you spot what matters. This section grows as you log more data.</InfoBanner>

 {/* Symptom frequency */}
 <div style={c.card}>
 <div style={c.sTitle}>Symptoms Over Time</div>
 {kidSymptoms.length < 3 ? (
 <div style={{ color:theme.muted, fontSize:13 }}>Log at least 3 symptoms to see patterns.</div>
 ) : (() => {
 const counts = {};
 kidSymptoms.forEach(s => { counts[s.symptom] = (counts[s.symptom]||0)+1; });
 const sorted = Object.entries(counts).sort((a,b)=>b[1]-a[1]).slice(0,6);
 const max = sorted[0][1];
 return sorted.map(([name,count]) => (
 <div key={name} style={{ marginBottom:12 }}>
 <div style={{ display:"flex", justifyContent:"space-between", marginBottom:4 }}>
 <div style={{ fontSize:13, fontFamily:"'Inter',sans-serif" }}>{name}</div>
 <div style={{ fontSize:12, color:theme.muted }}>{count}x</div>
 </div>
 <div style={{ background:"#f0ebe4", borderRadius:999, height:6, overflow:"hidden" }}>
 <div style={{ width:`${(count/max)*100}%`, background:theme.coral, height:"100%", borderRadius:999 }} />
 </div>
 </div>
 ));
 })()}
 </div>

 {/* Growth trend */}
 {kidGrowth.length >= 2 && (
 <div style={c.card}>
 <div style={c.sTitle}>Growth Trend</div>
 <div style={{ display:"flex", gap:8, flexWrap:"wrap" }}>
 {[...kidGrowth].sort((a,b)=>a.date.localeCompare(b.date)).slice(-4).map((g,i)=>(
 <div key={i} style={{ flex:1, minWidth:70, background:`${theme.green}0a`, border:`1px solid ${theme.green}22`, borderRadius:6, padding:"10px 12px", textAlign:"center" }}>
 <div style={{ fontSize:9, color:theme.muted, textTransform:"uppercase", letterSpacing:"0.08em", fontFamily:"'Inter',sans-serif", marginBottom:4 }}>{g.date.slice(5)}</div>
 {g.height && <div style={{ fontSize:13, fontWeight:300, color:theme.green, fontFamily:"'Inter',sans-serif" }}>{g.height}cm</div>}
 {g.weight && <div style={{ fontSize:13, fontWeight:300, color:theme.accent, fontFamily:"'Inter',sans-serif" }}>{g.weight}kg</div>}
 </div>
 ))}
 </div>
 </div>
 )}

 {/* Sleep patterns */}
 {kidSleepLog.length >= 3 && (
 <div style={c.card}>
 <div style={c.sTitle}>Sleep Patterns</div>
 {(() => {
 const naps = kidSleepLog.filter(s=>s.type==="Nap");
 const nights = kidSleepLog.filter(s=>s.type==="Nighttime Sleep");
 const avgNap = naps.length ? Math.round(naps.reduce((a,b)=>a+(parseInt(b.duration)||0),0)/naps.length) : 0;
 const avgNight = nights.length ? Math.round(nights.reduce((a,b)=>a+(parseInt(b.duration)||0),0)/nights.length) : 0;
 return (
 <div style={{ display:"flex", gap:8 }}>
 {avgNap>0 && <div style={{ flex:1, background:`${theme.purple}0a`, border:`1px solid ${theme.purple}22`, borderRadius:6, padding:"12px", textAlign:"center" }}>
 <div style={{ fontSize:20, fontWeight:300, color:theme.purple, fontFamily:"'Inter',sans-serif" }}>{avgNap}m</div>
 <div style={{ fontSize:9, color:theme.muted, textTransform:"uppercase", letterSpacing:"0.06em", fontFamily:"'Inter',sans-serif", marginTop:4 }}>Avg Nap</div>
 </div>}
 {avgNight>0 && <div style={{ flex:1, background:`${theme.blue}0a`, border:`1px solid ${theme.blue}22`, borderRadius:6, padding:"12px", textAlign:"center" }}>
 <div style={{ fontSize:20, fontWeight:300, color:theme.blue, fontFamily:"'Inter',sans-serif" }}>{Math.round(avgNight/60)}h {avgNight%60}m</div>
 <div style={{ fontSize:9, color:theme.muted, textTransform:"uppercase", letterSpacing:"0.06em", fontFamily:"'Inter',sans-serif", marginTop:4 }}>Avg Night</div>
 </div>}
 </div>
 );
 })()}
 </div>
 )}

 {/* Vaccine progress */}
 <div style={c.card}>
 <div style={c.sTitle}>Vaccine Progress</div>
 {(() => {
 const total = kidVaccineList.length;
 const given = kidVaccineList.filter(v=>v.given).length;
 const pct = total ? Math.round((given/total)*100) : 0;
 return (
 <div>
 <div style={{ display:"flex", justifyContent:"space-between", marginBottom:8 }}>
 <div style={{ fontSize:13, fontFamily:"'Inter',sans-serif" }}>{given} of {total} vaccines complete</div>
 <div style={{ fontSize:13, fontWeight:300, color:theme.green, fontFamily:"'Inter',sans-serif" }}>{pct}%</div>
 </div>
 <div style={{ background:"#f0ebe4", borderRadius:999, height:8, overflow:"hidden" }}>
 <div style={{ width:`${pct}%`, background:theme.green, height:"100%", borderRadius:999, transition:"width 0.4s" }} />
 </div>
 </div>
 );
 })()}
 </div>

 <div style={{ fontSize:10, color:theme.muted, textAlign:"center", fontFamily:"'Inter',sans-serif", lineHeight:1.7 }}>
 Trends grow richer as you log more data. Keep going!
 </div>
 </>}

 {view==="kidReports" && <>
 <h2 style={{ margin:"0 0 16px", fontWeight:400, fontFamily:"'Cormorant Garamond',serif", fontStyle:"italic", fontSize:30 }}>{selectedKid.name}'s Reports</h2>
 <InfoBanner gradient="#faf8f5">Generate a PDF summary to bring to any appointment or share with a new provider. Premium feature.</InfoBanner>

 {[
 {
 title:"Full Health Summary",
 desc:"Everything in one document -- symptoms, medications, visits, growth, vaccines, vitals, allergies, and milestones. Perfect for a new pediatrician or specialist.",
 color:theme.accent,
 stats:[`${kidSymptoms.length} symptoms`, `${kidMeds.length} medications`, `${kidVisits.length} visits`],
 },
 {
 title:"Vaccination Record",
 desc:"Complete vaccine history with dates and lot numbers, formatted for school enrollment, travel, or a new provider.",
 color:theme.green,
 stats:[`${vaccines.filter(v=>v.kidId===selectedKid.id).length} vaccines logged`],
 },
 {
 title:"Growth Chart Report",
 desc:"Height, weight, and head circumference over time with a visual chart. Great for specialist referrals.",
 color:theme.teal,
 stats:[`${kidGrowth.length} measurements logged`],
 },
 {
 title:"Visit History",
 desc:"All doctor visits with diagnoses, follow-up instructions, and notes in chronological order.",
 color:theme.blue,
 stats:[`${kidVisits.length} visits logged`],
 },
 {
 title:"Allergy & Medication Summary",
 desc:"All known allergies with action plans and current medications -- ideal for school nurses, camps, or new caregivers.",
 color:theme.coral,
 stats:[`${kidAllergyList.length} allergies`, `${kidMeds.filter(m=>m.active).length} active meds`],
 },
 {
 title:"Developmental Milestones Report",
 desc:"Full CDC milestone progress across all four developmental domains with achieved dates.",
 color:theme.purple,
 stats:[`${kidMilestones.length} milestones tracked`],
 },
 ].map((report,i)=>(
 <div key={i} style={{ ...c.card, cursor:"pointer" }}>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"flex-start", gap:12 }}>
 <div style={{ flex:1 }}>
 <div style={{ fontSize:13, fontWeight:500, fontFamily:"'Inter',sans-serif", color:report.color, marginBottom:4 }}>{report.title}</div>
 <div style={{ fontSize:12, color:theme.muted, lineHeight:1.7, fontFamily:"'Inter',sans-serif", marginBottom:8 }}>{report.desc}</div>
 <div style={{ display:"flex", gap:6, flexWrap:"wrap" }}>
 {report.stats.map((s,si)=>(
 <span key={si} style={{ fontSize:10, color:report.color, background:`${report.color}10`, border:`1px solid ${report.color}28`, borderRadius:3, padding:"2px 8px", fontFamily:"'Inter',sans-serif", letterSpacing:"0.04em" }}>{s}</span>
 ))}
 </div>
 </div>
 <div style={{ padding:"8px 14px", borderRadius:4, background:`${report.color}12`, border:`1px solid ${report.color}33`, fontSize:11, fontWeight:500, letterSpacing:"0.06em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif", color:report.color, whiteSpace:"nowrap", flexShrink:0, alignSelf:"center" }}>
 Export PDF
 </div>
 </div>
 </div>
 ))}

 <div style={{ ...c.card, background:`${theme.yellow}0a`, border:`1px solid ${theme.yellow}28` }}>
 <div style={{ fontSize:10, color:theme.muted, letterSpacing:"0.1em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif", marginBottom:8 }}>Coming in Version 2.0</div>
 <div style={{ fontSize:13, color:theme.text, lineHeight:1.8, fontFamily:"'Inter',sans-serif" }}>
 PDF export will be fully functional in the live app using {selectedKid.name}'s real logged data. Reports will be available to download, email, or share directly from the app.
 </div>
 </div>
 </>}

 {view==="symptoms" && <>
 <PageHeader title="Symptom Log" btnLabel="Add Symptom" onAdd={()=>openAdd("symptoms",F.symptom,"symptoms",true)} />
 {kidSymptoms.length===0 && <div style={{ color:theme.muted }}>No symptoms logged yet.</div>}
 {kidSymptoms.map(s=>(
 <EntryCard openEdit={openEdit} setConfirmDelete={setConfirmDelete} c={c} key={s.id} item={s} dataKey="symptoms" label={s.symptom} fields={F.symptom} kidScoped>
 <div style={{ display:"flex", justifyContent:"space-between", marginBottom:6 }}><div style={{ fontWeight:500 }}>{s.symptom}</div><span style={c.badge(severityColor(s.severity))}>{s.severity}</span></div>
 <div style={{ fontSize:13, color:theme.muted }}>{s.date} . {s.notes}</div>
 </EntryCard>
 ))}
 </>}

 {view==="medications" && <>
 <PageHeader title="Medications" btnLabel="Add Medication" onAdd={()=>openAdd("meds",F.med,"meds",true)} />
 {kidMeds.length===0 && <div style={{ color:theme.muted }}>No medications logged yet.</div>}
 {kidMeds.map(m=>(
 <EntryCard openEdit={openEdit} setConfirmDelete={setConfirmDelete} c={c} key={m.id} item={m} dataKey="meds" label={m.name} fields={F.med} kidScoped>
 <div style={{ display:"flex", justifyContent:"space-between", marginBottom:6 }}><div style={{ fontWeight:500 }}> {m.name}</div><span style={c.badge(m.active?theme.green:theme.muted)}>{m.active?"Active":"Inactive"}</span></div>
 <div style={{ fontSize:13, color:theme.muted }}>Dose: {m.dose} . {m.freq} . Started {m.startDate}</div>
 </EntryCard>
 ))}
 </>}

 {view==="visits" && <>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:16, flexWrap:"wrap", gap:10 }}>
 <h2 style={{ margin:0, fontWeight:400, fontFamily:"'Cormorant Garamond',serif", fontStyle:"italic", fontSize:30 }}>Doctor Visits</h2>
 <div style={{ display:"flex", gap:8 }}>
 <button style={{ ...c.btn(theme.teal) }} onClick={()=>setShowVisitScanner(true)}>Scan Summary</button>
 <button style={c.btn()} onClick={()=>openAdd("visits",F.visit,"visits",true)}>Add Visit</button>
 </div>
 </div>
 {showVisitScanner && <VisitScanner kid={selectedKid} onSave={(data)=>{ setVisits(prev=>[...prev,{id:Date.now(),kidId:selectedKid.id,...data}]); setShowVisitScanner(false); }} onClose={()=>setShowVisitScanner(false)} />}
 {kidVisits.length===0 && !showVisitScanner && <div style={{ color:theme.muted }}>No visits logged yet.</div>}
 {[...kidVisits].reverse().map(v=>(
 <EntryCard openEdit={openEdit} setConfirmDelete={setConfirmDelete} c={c} key={v.id} item={v} dataKey="visits" label={v.reason} fields={F.visit} kidScoped>
 <div style={{ fontWeight:500, fontSize:13, marginBottom:4, fontFamily:"'Inter',sans-serif" }}>{v.reason}</div>
 <div style={{ fontSize:12, color:theme.muted }}>{v.date}{v.doctor ? " . "+v.doctor : ""}{v.clinic ? " . "+v.clinic : ""}</div>
 {v.diagnosis && <div style={{ fontSize:12, marginTop:6 }}><span style={{ color:theme.muted, letterSpacing:"0.04em", textTransform:"uppercase", fontSize:10 }}>Diagnosis </span>{v.diagnosis}</div>}
 {v.followUp && <div style={{ fontSize:12, marginTop:4 }}><span style={{ color:theme.muted, letterSpacing:"0.04em", textTransform:"uppercase", fontSize:10 }}>Follow-up </span>{v.followUp}</div>}
 {v.notes && <div style={{ fontSize:13, color:theme.muted, marginTop:6, fontStyle:"italic", fontFamily:"'Cormorant Garamond',serif" }}>{v.notes}</div>}
 </EntryCard>
 ))}
 </>}

 {view==="growth" && <>
 <PageHeader title="Growth Tracking" btnLabel="Add Measurement" btnColor={theme.green} onAdd={()=>openAdd("growth",F.growth,"growth",true)} />
 <InfoBanner gradient="linear-gradient(135deg,#f3f7f5,#f0f5f7)">Tracking height, weight, and head circumference. Head circumference is especially important for children under 2.</InfoBanner>
 {kidGrowth.length===0 && <div style={{ color:theme.muted }}>No growth data yet.</div>}
 {kidGrowth.map(g=>(
 <EntryCard openEdit={openEdit} setConfirmDelete={setConfirmDelete} c={c} key={g.id} item={g} dataKey="growth" label={`Growth ${g.date}`} fields={F.growth} kidScoped>
 <div style={{ fontSize:13, color:theme.muted, marginBottom:12 }}>{g.date}</div>
 <div style={{ display:"flex", gap:20, flexWrap:"wrap" }}>
 <div><div style={{ fontSize:24, fontWeight:500, color:theme.accent }}>{g.height}<span style={{ fontSize:13 }}>cm</span></div><div style={{ fontSize:11, color:theme.muted }}>Height</div></div>
 <div><div style={{ fontSize:24, fontWeight:500, color:theme.green }}>{g.weight}<span style={{ fontSize:13 }}>kg</span></div><div style={{ fontSize:11, color:theme.muted }}>Weight</div></div>
 {g.headCirc&&<div><div style={{ fontSize:24, fontWeight:500, color:theme.purple }}>{g.headCirc}<span style={{ fontSize:13 }}>cm</span></div><div style={{ fontSize:11, color:theme.muted }}>Head Circ.</div></div>}
 </div>
 </EntryCard>
 ))}
 </>}

 {view==="vaccines" && <>
 <PageHeader title="Vaccines & Birth Meds" btnLabel="+ Log Given" btnColor={theme.purple} onAdd={()=>openAdd("vaccines",F.vaccine,"vaccines",true)} />

 {/* AAP source badge */}
 <div style={{ display:"flex", alignItems:"center", gap:10, marginBottom:16, padding:"12px 16px", background:"#f3f6f8", borderRadius:6, border:`1px solid ${theme.blue}33` }}>
 <span style={{ fontSize:22 }}></span>
 <div>
 <div style={{ fontWeight:500, fontSize:13, color:theme.blue }}>AAP 2026 Immunization Schedule</div>
 <div style={{ fontSize:11, color:theme.muted }}>Source: American Academy of Pediatrics . aap.org/ImmunizationSchedule</div>
 <div style={{ fontSize:11, color:theme.muted }}>Endorsed by 230+ medical organizations. Always consult your pediatrician.</div>
 </div>
 </div>

 {/* Important note */}
 <InfoBanner gradient="linear-gradient(135deg,#faf8f5,#f5f0ea)">
 In January 2026 the CDC reduced its vaccine schedule. The AAP -- along with the AMA and 10+ major medical organizations -- continues to recommend the full schedule below based on U.S.-specific disease risk and evidence. Follow your pediatrician's guidance.
 </InfoBanner>

 {/* AAP Schedule by age group */}
 {vaccineSchedule.map(group => {
 const groupGiven = kidVaccineList.filter(kv => group.items.some(i => kv.name === i.name));
 const pct = Math.round((groupGiven.length / group.items.length) * 100);
 return (
 <div key={group.ageGroup} style={{ ...c.card, borderLeft:`4px solid ${group.color}` }}>
 {/* Age group header */}
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:10 }}>
 <div style={{ display:"flex", alignItems:"center", gap:10 }}>
 <span style={{ fontSize:22 }}>{group.icon}</span>
 <div>
 <div style={{ fontWeight:500, fontSize:16, color:group.color }}>{group.ageGroup}</div>
 <div style={{ fontSize:11, color:theme.muted }}>{groupGiven.length} of {group.items.length} recorded</div>
 </div>
 </div>
 <span style={c.badge(pct===100 ? theme.green : group.color)}>{pct===100 ? " Complete" : `${pct}%`}</span>
 </div>

 {/* Progress bar */}
 <div style={{ background:theme.border, borderRadius:999, height:5, overflow:"hidden", marginBottom:12 }}>
 <div style={{ width:`${pct}%`, background:`linear-gradient(90deg,${group.color},${theme.green})`, height:"100%", borderRadius:999, transition:"width 0.4s" }} />
 </div>

 {/* Items */}
 {group.items.map((item, i) => {
 const given = kidVaccineList.find(kv => kv.name === item.name);
 return (
 <div key={i} style={{ display:"flex", alignItems:"flex-start", gap:12, padding:"10px 0", borderBottom: i < group.items.length-1 ? `1px solid ${theme.border}` : "none" }}>
 <div style={{ width:24, height:24, borderRadius:6, background: given ? theme.green : `${group.color}22`, border:`1px solid ${given ? theme.green : group.color}`, flexShrink:0, display:"flex", alignItems:"center", justifyContent:"center", fontSize:12, color: given ? "#fff" : group.color, marginTop:1 }}>
 {given ? "" : item.isMed ? "" : ""}
 </div>
 <div style={{ flex:1 }}>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"flex-start", flexWrap:"wrap", gap:4 }}>
 <div style={{ fontWeight:500, fontSize:13, color: given ? theme.muted : theme.text, textDecoration: given ? "line-through" : "none", flex:1 }}>{item.name}</div>
 {item.isMed && <span style={c.badge(theme.orange)}>Medication</span>}
 {given && <span style={c.badge(theme.green)}> {given.date}</span>}
 </div>
 <div style={{ fontSize:11, color:theme.muted, marginTop:2, lineHeight:1.5 }}>{item.detail}</div>
 </div>
 </div>
 );
 })}
 </div>
 );
 })}

 {/* Logged vaccines */}
 <h3 style={{ fontWeight:500, fontSize:16, marginBottom:12, marginTop:8 }}>Logged Records</h3>
 {kidVaccineList.length===0 && <div style={{ color:theme.muted, marginBottom:16 }}>No vaccines logged yet. Tap "+ Log Given" to record one.</div>}
 {kidVaccineList.map(v=>(
 <EntryCard openEdit={openEdit} setConfirmDelete={setConfirmDelete} c={c} key={v.id} item={v} dataKey="vaccines" label={v.name} fields={F.vaccine} kidScoped>
 <div style={{ display:"flex", justifyContent:"space-between", flexWrap:"wrap", gap:6 }}>
 <div style={{ fontWeight:500 }}> {v.name}</div>
 <div style={{ display:"flex", gap:6 }}>
 <div style={{ fontSize:13, color:theme.muted }}>{v.date}</div>
 <span style={c.badge(theme.green)}> Given</span>
 </div>
 </div>
 {v.notes && <div style={{ fontSize:13, color:theme.muted, marginTop:4 }}>{v.notes}</div>}
 </EntryCard>
 ))}
 </>}

 {view==="vitals" && <>
 <PageHeader title="Vitals & Labs" btnLabel="+ Log Vitals" btnColor={theme.coral} onAdd={()=>openAdd("kidVitals",F.kidVital,"kidVitals",true)} />
 <div style={{ marginBottom:16 }}><button style={c.smallBtn(theme.blue)} onClick={()=>openAdd("kidLabs",F.kidLab,"kidLabs",true)}>Add Lab Result</button></div>
 <div style={c.sTitle}>Vital Signs</div>
 {kidVitalsList.length===0&&<div style={{ color:theme.muted, marginBottom:16 }}>No vitals logged yet.</div>}
 {kidVitalsList.map(v=><VitalsCard key={v.id} vital={v} dataKey="kidVitals" fields={F.kidVital} kidScoped />)}
 <div style={c.sTitle}>Lab Results</div>
 {kidLabsList.length===0&&<div style={{ color:theme.muted }}>No labs logged yet.</div>}
 {kidLabsList.map(l=><LabCard key={l.id} lab={l} dataKey="kidLabs" fields={F.kidLab} kidScoped />)}
 </>}

 {view==="milestones" && <>
 <PageHeader title="Developmental Milestones" />
 <InfoBanner gradient="linear-gradient(135deg,#faf8f5,#f5f0ea)">
 Based on the CDC "Learn the Signs. Act Early." checklist (2022). Tap any milestone to mark it achieved. Every child develops at their own pace -- this is a guide, not a strict timeline. Not a substitute for professional screening.
 </InfoBanner>

 {/* CDC source badge */}
 <div style={{ display:"flex", alignItems:"center", gap:8, marginBottom:20, padding:"10px 16px", background:"#f3f6f8", borderRadius:6, border:`1px solid ${theme.blue}33` }}>
 <span style={{ fontSize:18 }}></span>
 <div>
 <div style={{ fontWeight:500, fontSize:13, color:theme.blue }}>CDC Official Checklist</div>
 <div style={{ fontSize:11, color:theme.muted }}>Source: cdc.gov/act-early . Last updated 2022</div>
 </div>
 </div>

 {Object.entries(milestoneData).map(([age, categories])=>{
 // flatten all items for counting
 const allItems = Object.values(categories).flat();
 const achieved = kidMilestones.filter(m=>m.age===age);
 const isOpen = expandedMilestone===age;
 const pct = allItems.length ? Math.round((achieved.length/allItems.length)*100) : 0;

 return (
 <div key={age} style={c.card}>
 {/* Age header */}
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", cursor:"pointer" }} onClick={()=>setExpandedMilestone(isOpen?null:age)}>
 <div>
 <div style={{ fontWeight:500, fontSize:16 }}> {age}</div>
 <div style={{ fontSize:12, color:theme.muted, marginTop:2 }}>{achieved.length} of {allItems.length} achieved</div>
 </div>
 <div style={{ display:"flex", alignItems:"center", gap:8 }}>
 <span style={c.badge(pct===100?theme.green:pct>50?theme.blue:theme.yellow)}>{pct===100?" Complete":`${pct}%`}</span>
 <span style={{ color:theme.muted, fontSize:14 }}>{isOpen?"":""}</span>
 </div>
 </div>

 {/* Progress bar */}
 <div style={{ marginTop:10, background:theme.border, borderRadius:999, height:6, overflow:"hidden" }}>
 <div style={{ width:`${pct}%`, background:`linear-gradient(90deg,${theme.accent},${theme.green})`, height:"100%", borderRadius:999, transition:"width 0.4s" }} />
 </div>

 {/* Category sections */}
 {isOpen && (
 <div style={{ marginTop:16, borderTop:`1px solid ${theme.border}`, paddingTop:16 }}>
 {Object.entries(categories).map(([category, items])=>(
 <div key={category} style={{ marginBottom:14 }}>
 <div style={{ fontSize:12, fontWeight:500, color:theme.accent, marginBottom:8, letterSpacing:"0.04em" }}>{category}</div>
 {items.map((item,i)=>{
 const done = kidMilestones.find(m=>m.age===age&&m.milestone===item);
 return (
 <div key={i} style={c.checkItem} onClick={()=>{
 if(!done) setMilestones([...milestones,{ id:Date.now(), kidId:selectedKid.id, age, milestone:item, category, achieved:true, date:today, notes:"" }]);
 else setMilestones(milestones.filter(m=>!(m.kidId===selectedKid.id&&m.age===age&&m.milestone===item)));
 }}>
 <div style={c.checkBox(!!done)}>{done?"":""}</div>
 <div style={{ flex:1 }}>
 <div style={{ fontSize:13, textDecoration:done?"line-through":"none", color:done?theme.muted:theme.text, lineHeight:1.5 }}>{item}</div>
 {done&&<div style={{ fontSize:11, color:theme.green, marginTop:2 }}> Achieved {done.date}</div>}
 </div>
 </div>
 );
 })}
 </div>
 ))}
 <div style={{ marginTop:8, fontSize:11, color:theme.muted, fontStyle:"italic" }}>
 Talk to your child's doctor if you have any concerns about their development.
 </div>
 </div>
 )}
 </div>
 );
 })}
 </>}

 {view==="firsts" && selectedKid.age < 5 && <>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:8, flexWrap:"wrap", gap:10 }}>
 <div>
 <h2 style={{ margin:0, fontWeight:500 }}>{selectedKid.name}'s Firsts</h2>
 <div style={{ fontSize:13, color:theme.muted, marginTop:2 }}>Every precious moment, captured forever.</div>
 </div>
 <button style={c.btn(theme.accent)} onClick={()=>openAdd("kidFirsts",F.first,"kidFirsts",true)}>Add a First</button>
 </div>

 {/* Warm intro banner */}
 <div style={{ ...c.card, background:"linear-gradient(135deg,#f5f0ea,#ede8e0)", border:"none", marginBottom:16 }}>
 <p style={{ margin:0, fontSize:13, lineHeight:1.8, color:theme.text }}>
 When mom brain is getting the best of you and time is flying by -- log every first right here, in real time. No baby book, no guilt, no forgetting. Just tap and it's saved forever. 
 </p>
 </div>

 {/* Suggestions -- things to log */}
 {kidFirstsList.length < 5 && (
 <div style={c.card}>
 <div style={c.sTitle}> Firsts to Capture -- Tap to Log</div>
 <div style={{ display:"flex", flexWrap:"wrap", gap:8 }}>
 {[
 { title:"First Smile", category:"Social" },
 { title:"First Laugh", category:"Social" },
 { title:"First Time Sleeping Through the Night", category:"Sleep" },
 { title:"First Solid Food", category:"Feeding" },
 { title:"First Word", category:"Communication" },
 { title:"First Roll Over", category:"Movement" },
 { title:"First Time Sitting Up",category:"Movement" },
 { title:"First Crawl", category:"Movement" },
 { title:"First Steps", category:"Movement" },
 { title:"First Tooth", category:"Health & Body" },
 { title:"First Haircut", category:"Health & Body" },
 { title:"First Bath", category:"Health & Body" },
 { title:"First Time at the Beach", category:"Experiences"},
 { title:"First Holiday", category:"Experiences" },
 { title:"First Time Meeting a Pet", category:"Experiences"},
 { title:"First Clap", category:"Social" },
 { title:"First Wave Bye-Bye", category:"Social" },
 { title:"First Peek-a-Boo", category:"Social" },
 { title:"First Taste of Ice Cream", category:"Feeding" },
 { title:"First Reaction to Music", category:"Personality"},
 ].filter(s => !kidFirstsList.find(f => f.title === s.title))
 .slice(0, 12)
 .map((s, i) => {
 const catColor = {
 "Social":"#b5836a","Movement":"#7a9e87","Feeding":"#c9a96e",
 "Communication":"#7a96a8","Sleep":"#8f8aa0","Health & Body":"#b5836a",
 "Experiences":"#6a9e96","Personality":"#c0614a",
 }[s.category] || theme.muted;
 return (
 <button key={i}
 onClick={()=>{ setForm({ title:s.title, category:s.category, date:today }); setModal({ type:"first", fields:F.first, dataKey:"kidFirsts", kidScoped:true, editing:false }); }}
 style={{ padding:"7px 14px", borderRadius:999, background:`${catColor}15`, color:catColor, border:`1px solid ${catColor}44`, cursor:"pointer", fontSize:12, fontWeight:500, transition:"all 0.2s" }}>
 {s.title}
 </button>
 );
 })}
 </div>
 </div>
 )}

 {/* Stats */}
 {kidFirstsList.length > 0 && (
 <div style={c.statGrid}>
 {Object.entries(
 kidFirstsList.reduce((acc, f) => { acc[f.category]=(acc[f.category]||0)+1; return acc; }, {})
 ).map(([cat, count], i) => {
 const catColor = {
 "Social":"#b5836a","Movement":"#7a9e87","Feeding":"#c9a96e",
 "Communication":"#7a96a8","Sleep":"#8f8aa0","Health & Body":"#b5836a",
 "Experiences":"#6a9e96","Personality":"#c0614a","Other":theme.muted,
 }[cat] || theme.muted;
 return (
 <div key={i} style={c.stat(catColor)}>
 <div style={{ ...c.statNum, color:catColor }}>{count}</div>
 <div style={c.statLabel}>{cat}</div>
 </div>
 );
 })}
 </div>
 )}

 {/* Firsts cards -- scrapbook style */}
 {kidFirstsList.length === 0 && (
 <div style={{ ...c.card, textAlign:"center", padding:40 }}>
 <div style={{ fontSize:48, marginBottom:12 }}></div>
 <div style={{ fontWeight:500, fontSize:18, marginBottom:8 }}>No firsts logged yet!</div>
 <div style={{ color:theme.muted, fontSize:14, marginBottom:20 }}>Tap a suggestion above or "Add a First" to capture {selectedKid.name}'s precious moments.</div>
 </div>
 )}

 {[...kidFirstsList].sort((a,b)=>new Date(b.date)-new Date(a.date)).map(f => {
 const catColor = {
 "Social":"#b5836a","Movement":"#7a9e87","Feeding":"#c9a96e",
 "Communication":"#7a96a8","Sleep":"#8f8aa0","Health & Body":"#b5836a",
 "Experiences":"#6a9e96","Personality":"#c0614a","Other":theme.muted,
 }[f.category] || theme.muted;
 return (
 <div key={f.id} style={{ ...c.card, borderLeft:`5px solid ${catColor}`, position:"relative", background:"linear-gradient(135deg,#fff,#fffaf8)" }}>
 <div style={{ position:"absolute", top:14, right:14, display:"flex", gap:4 }}>
 <button style={c.iconBtn(theme.blue)} onClick={()=>openEdit(f,"first",F.first,"kidFirsts",true)}></button>
 <button style={c.iconBtn(theme.coral)} onClick={()=>setConfirmDelete({ dataKey:"kidFirsts", id:f.id, label:f.title })}></button>
 </div>
 <div style={{ paddingRight:60 }}>
 {/* Header */}
 <div style={{ display:"flex", alignItems:"flex-start", gap:10, marginBottom:10 }}>
 <span style={{ fontSize:32 }}></span>
 <div>
 <div style={{ fontWeight:500, fontSize:18, color:theme.text }}>{f.title}</div>
 <div style={{ display:"flex", gap:8, flexWrap:"wrap", marginTop:4 }}>
 <span style={c.badge(catColor)}>{f.category}</span>
 {f.date && <span style={c.badge(theme.muted)}> {f.date}</span>}
 {f.ageAtTime && <span style={c.badge(theme.purple)}> {f.ageAtTime}</span>}
 </div>
 </div>
 </div>

 {/* Story */}
 {f.story && (
 <div style={{ background:`${catColor}10`, border:`1px solid ${catColor}33`, borderRadius:6, padding:"10px 14px", marginBottom:10, fontSize:14, lineHeight:1.8, color:theme.text, fontStyle:"italic" }}>
 "{f.story}"
 </div>
 )}

 {/* Mom feeling */}
 {f.momFeeling && (
 <div style={{ display:"flex", gap:8, alignItems:"flex-start", marginBottom:8 }}>
 <span style={{ fontSize:16, flexShrink:0 }}></span>
 <div style={{ fontSize:13, color:theme.accent, fontWeight:500, lineHeight:1.6 }}>{f.momFeeling}</div>
 </div>
 )}

 {/* Who was there */}
 {f.witnesses && (
 <div style={{ fontSize:12, color:theme.muted }}>
 Witnessed by: <strong style={{ color:theme.text }}>{f.witnesses}</span>
 </div>
 )}
 </div>
 </div>
 );
 })}
 </>}

 {view==="infantLog" && <>
 <PageHeader title="Infant Log" />

 {/* Why Tracking Matters -- dropdown */}
 <div style={{ ...c.card, cursor:"pointer", borderLeft:`3px solid ${theme.accent}` }} onClick={()=>setIlSection(ilSection==="science"?null:"science")}>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center" }}>
 <div>
 <div style={{ fontSize:13, fontWeight:500, color:theme.accent, fontFamily:"'Inter',sans-serif", marginBottom:2 }}>Why Tracking Matters</div>
 <div style={{ fontSize:11, color:theme.muted, fontFamily:"'Inter',sans-serif" }}>The science behind mom brain -- and why logging helps.</div>
 </div>
 <div style={{ fontSize:12, color:theme.muted }}>{ilSection==="science"?"â–²":"â–¼"}</div>
 </div>
 {ilSection==="science" && (
 <div style={{ marginTop:14, borderTop:`1px solid ${theme.border}`, paddingTop:14 }}>
 <p style={{ margin:"0 0 12px", fontSize:13, lineHeight:1.8, color:theme.text, fontFamily:"'Inter',sans-serif" }}>
 Research shows up to 80% of new mothers experience postpartum cognitive changes -- mom brain is real. It is a documented neurological shift driven by:
 </p>
 {[
 { title:"Sleep deprivation", desc:"Losing even 1-2 hours significantly impairs short-term memory. New parents lose an average of 44 days of sleep in the first year." },
 { title:"Hormonal changes", desc:"Estrogen and progesterone drop dramatically after birth. These hormones directly support memory consolidation and cognitive function." },
 { title:"Brain remodeling", desc:"The maternal brain restructures itself postpartum -- pruning and rewiring to prioritize infant care. This is temporary." },
 { title:"Cognitive overload", desc:"The mental load of caring for a newborn is immense. When overwhelmed, the brain deprioritizes non-urgent memory storage." },
 ].map((item,i)=>(
 <div key={i} style={{ padding:"10px 12px", background:"#faf8f5", borderRadius:6, marginBottom:6 }}>
 <div style={{ fontSize:12, fontWeight:500, fontFamily:"'Inter',sans-serif", marginBottom:2 }}>{item.title}</div>
 <div style={{ fontSize:12, color:theme.muted, lineHeight:1.6 }}>{item.desc}</div>
 </div>
 ))}
 <div style={{ fontSize:13, fontStyle:"italic", color:theme.accent, lineHeight:1.7, marginTop:10, fontFamily:"'Cormorant Garamond',serif" }}>
 Log for peace of mind -- a tool to protect you and your baby when your brain is doing its hardest work.
 </div>
 </div>
 )}
 </div>

 {/* Nurse-Approved Strategies -- dropdown */}
 <div style={{ ...c.card, cursor:"pointer", borderLeft:`3px solid ${theme.teal}`, marginBottom:16 }} onClick={()=>setIlSection(ilSection==="strategies"?null:"strategies")}>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center" }}>
 <div>
 <div style={{ fontSize:13, fontWeight:500, color:theme.teal, fontFamily:"'Inter',sans-serif", marginBottom:2 }}>Nurse-Approved Strategies</div>
 <div style={{ fontSize:11, color:theme.muted, fontFamily:"'Inter',sans-serif" }}>Tips for staying organized when sleep-deprived.</div>
 </div>
 <div style={{ fontSize:12, color:theme.muted }}>{ilSection==="strategies"?"â–²":"â–¼"}</div>
 </div>
 {ilSection==="strategies" && (
 <div style={{ marginTop:14, borderTop:`1px solid ${theme.border}`, paddingTop:14 }}>
 {[
 { title:"Log immediately", desc:"Log a feeding or diaper the moment it happens. Even a 5-minute delay can make you second-guess yourself." },
 { title:"Use the last log as your anchor", desc:"Before each feeding, glance at the last entry. Was it 2 hours ago? Left side last time? Your most recent entries are always at the top." },
 { title:"Share access with your partner", desc:"Two sets of eyes reduce errors. Show your partner how to log so nighttime handoffs are documented by whoever is awake." },
 { title:"Watch for patterns", desc:"After a few days of logging, patterns emerge. Patterns help you anticipate needs and spot anything unusual early." },
 { title:"Bring your log to well-visits", desc:"Pediatricians love data. Wet diapers per day, feeding frequency, and amounts all matter diagnostically." },
 { title:"Be kind to yourself", desc:"Forgetting is neurological, not negligence. This app exists precisely so that forgetting is okay. Log what you can, when you can." },
 ].map((item,i)=>(
 <div key={i} style={{ padding:"10px 12px", background:"#faf8f5", borderRadius:6, marginBottom:6 }}>
 <div style={{ fontSize:12, fontWeight:500, fontFamily:"'Inter',sans-serif", marginBottom:2 }}>{item.title}</div>
 <div style={{ fontSize:12, color:theme.muted, lineHeight:1.6 }}>{item.desc}</div>
 </div>
 ))}
 </div>
 )}
 </div>

 {/* Quick stats for today */}
 {(() => {
 const todayFeeds = kidFeedings.filter(f => f.date === today);
 const todayDiapers= kidDiapers.filter(d => d.date === today);
 const totalOz = todayFeeds.reduce((s, f) => s + (parseFloat(f.amount) || 0), 0);
 return (
 <div style={c.statGrid}>
 <div style={c.stat(theme.accent )}>
 <div style={{ ...c.statNum, color:theme.accent }}>{todayFeeds.length}</div>
 <div style={c.statLabel}>Feedings Today</div>
 </div>
 <div style={c.stat(theme.blue )}>
 <div style={{ ...c.statNum, color:theme.blue }}>{totalOz > 0 ? `${totalOz}oz` : "--"}</div>
 <div style={c.statLabel}>Oz Today</div>
 </div>
 <div style={c.stat(theme.yellow)}>
 <div style={{ ...c.statNum, color:theme.yellow }}>{todayDiapers.filter(d=>d.type==="Wet"||d.type==="Both").length}</div>
 <div style={c.statLabel}>Wet Diapers</div>
 </div>
 <div style={c.stat(theme.green )}>
 <div style={{ ...c.statNum, color:theme.green }}>{todayDiapers.filter(d=>d.type==="Dirty"||d.type==="Both").length}</div>
 <div style={c.statLabel}>Dirty Diapers</div>
 </div>
 </div>
 );
 })()}

 {/* Healthy range reminder */}
 <div style={{ ...c.card, background:"#faf8f5", border:`1px solid ${theme.yellow}44`, marginBottom:16 }}>
 <div style={{ fontWeight:500, fontSize:13, marginBottom:8 }}>What to Watch For (Newborn-3 months)</div>
 <div style={{ display:"flex", flexWrap:"wrap", gap:8 }}>
 {[
 { label:"8-12 feedings/day", color:theme.accent },
 { label:"6+ wet diapers/day after day 4", color:theme.blue },
 { label:"3-4 dirty diapers/day (newborn)", color:theme.green },
 { label:"Feed every 2-3 hours", color:theme.purple },
 { label:"Alert your pediatrician if fewer than 6 wet diapers", color:theme.coral },
 ].map((tip, i) => (
 <span key={i} style={{ ...c.badge(tip.color), fontSize:12, padding:"6px 12px" }}>{tip.label}</span>
 ))}
 </div>
 </div>

 {/* Log buttons */}
 <div style={{ display:"flex", gap:10, marginBottom:20, flexWrap:"wrap" }}>
 <button style={c.btn(theme.accent)} onClick={()=>openAdd("feedings",F.feeding,"feedings",true)}>Log Feeding</button>
 <button style={c.btn(theme.yellow)} onClick={()=>openAdd("diapers",F.diaper,"diapers",true)}>Log Diaper</button>
 </div>

 {/* Feeding log */}
 <div style={c.sTitle}>Recent Feedings</div>
 {kidFeedings.length===0 && <div style={{ color:theme.muted, marginBottom:16 }}>No feedings logged yet.</div>}
 {[...kidFeedings].reverse().map(f=>(
 <EntryCard openEdit={openEdit} setConfirmDelete={setConfirmDelete} c={c} key={f.id} item={f} dataKey="feedings" label={f.type} fields={F.feeding} kidScoped>
 <div style={{ display:"flex", justifyContent:"space-between", marginBottom:4 }}>
 <div style={{ fontWeight:500 }}> {f.type}</div>
 <span style={c.badge(theme.accent)}>{f.amount}</span>
 </div>
 <div style={{ fontSize:13, color:theme.muted }}>{f.date} at {f.time}</div>
 {f.notes&&<div style={{ fontSize:13, marginTop:6 }}>{f.notes}</div>}
 </EntryCard>
 ))}

 {/* Diaper log */}
 <div style={{ ...c.sTitle, marginTop:8 }}>Recent Diapers</div>
 {kidDiapers.length===0 && <div style={{ color:theme.muted }}>No diapers logged yet.</div>}
 {[...kidDiapers].reverse().map(d=>(
 <EntryCard openEdit={openEdit} setConfirmDelete={setConfirmDelete} c={c} key={d.id} item={d} dataKey="diapers" label={d.type} fields={F.diaper} kidScoped>
 <div style={{ display:"flex", justifyContent:"space-between" }}>
 <div style={{ fontWeight:500 }}>{d.type==="Wet"?"":d.type==="Dirty"?"":""} {d.type}</div>
 <div style={{ fontSize:13, color:theme.muted }}>{d.date} . {d.time}</div>
 </div>
 {d.notes&&<div style={{ fontSize:13, marginTop:4 }}>{d.notes}</div>}
 </EntryCard>
 ))}
 </>}

 {view==="kidSleepTab" && <>
 <PageHeader title="Sleep Tracking & AI Planner" btnLabel="Log Sleep" btnColor={theme.purple} onAdd={()=>openAdd("kidSleep",F.kidSleep,"kidSleep",true)} />

 {/* AI Sleep Planner -- Premium Feature */}
 <AISleepPlanner kid={selectedKid} sleepLog={kidSleepLog} />

 {/* Sleep log */}
 <div style={{ fontWeight:500, fontSize:16, margin:"8px 0 12px" }}>Sleep Log</div>
 {kidSleepLog.length===0&&<div style={{ color:theme.muted, marginBottom:16 }}>No sleep logged yet. Start logging to unlock AI-powered schedule predictions!</div>}
 {[...kidSleepLog].reverse().map(s=>(
 <EntryCard openEdit={openEdit} setConfirmDelete={setConfirmDelete} c={c} key={s.id} item={s} dataKey="kidSleep" label={`${s.type} ${s.date}`} fields={F.kidSleep} kidScoped>
 <div style={{ display:"flex", justifyContent:"space-between", marginBottom:8 }}>
 <div style={{ fontWeight:500 }}>{s.type==="Nap"?" Nap":" Nighttime Sleep"}</div>
 <span style={c.badge(theme.purple)}>{s.duration} min</span>
 </div>
 <div style={{ fontSize:13, color:theme.muted }}>{s.date} . {s.start} â†’ {s.end}</div>
 {s.notes&&<div style={{ fontSize:13, marginTop:6 }}>{s.notes}</div>}
 </EntryCard>
 ))}
 </>}

 {view==="allergies" && <>
 <PageHeader title="Allergies" btnLabel="Add Allergy" btnColor={theme.coral} onAdd={()=>openAdd("kidAllergies",F.kidAllergy,"kidAllergies",true)} />

 {/* Important notice */}
 <div style={{ ...c.card, background:"linear-gradient(135deg,#fdf6f4,#faf8f5)", borderLeft:`4px solid ${theme.coral}`, marginBottom:16 }}>
 <div style={{ fontWeight:500, fontSize:14, color:theme.coral, marginBottom:6 }}>Medical Alert Information</div>
 <p style={{ margin:0, fontSize:13, lineHeight:1.7, color:theme.text }}>
 This record is for tracking purposes. Always share your child's allergy list with schools, daycares, coaches, and all healthcare providers. In an emergency, call <span style={{fontWeight:500}}>911</span> immediately.
 </p>
 </div>

 {/* Severity legend */}
 <div style={{ display:"flex", gap:8, flexWrap:"wrap", marginBottom:16 }}>
 {[{ label:"Mild -- Local reaction", color:theme.green },{ label:"Moderate -- Widespread reaction", color:theme.yellow },{ label:"Severe -- Anaphylaxis Risk", color:theme.coral }].map((s,i)=>(
 <span key={i} style={{ ...c.badge(s.color), fontSize:11 }}>{s.label}</span>
 ))}
 </div>

 {kidAllergyList.length===0 && (
 <div style={{ ...c.card, textAlign:"center", color:theme.muted, padding:32 }}>
 <div style={{ fontSize:36, marginBottom:8 }}></div>
 <div style={{ fontWeight:500 }}>No allergies recorded</div>
 <div style={{ fontSize:13, marginTop:4 }}>Tap "Add Allergy" to log one</div>
 </div>
 )}

 {kidAllergyList.map(a => {
 const sevColor = a.severity?.includes("Severe") ? theme.coral : a.severity==="Moderate" ? theme.yellow : theme.green;
 return (
 <EntryCard openEdit={openEdit} setConfirmDelete={setConfirmDelete} c={c} key={a.id} item={a} dataKey="kidAllergies" label={a.allergen} fields={F.kidAllergy} kidScoped>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"flex-start", marginBottom:8, flexWrap:"wrap", gap:6 }}>
 <div style={{ fontWeight:500, fontSize:17 }}> {a.allergen}</div>
 <div style={{ display:"flex", gap:6, flexWrap:"wrap" }}>
 <span style={c.badge(theme.blue)}>{a.category}</span>
 <span style={c.badge(sevColor)}>{a.severity}</span>
 </div>
 </div>
 {a.reaction && (
 <div style={{ fontSize:13, marginBottom:6 }}>
 <span style={{ fontWeight:500, color:theme.text }}>Reaction: </span>
 <span style={{ color:theme.muted }}>{a.reaction}</span>
 </div>
 )}
 {a.epiPen==="Yes" && (
 <div style={{ display:"inline-flex", alignItems:"center", gap:6, background:`${theme.coral}15`, border:`1px solid ${theme.coral}44`, borderRadius:999, padding:"4px 12px", marginBottom:8 }}>
 <span style={{ fontSize:14 }}></span>
 <span style={{ fontSize:12, fontWeight:500, color:theme.coral }}>EpiPen Prescribed</span>
 </div>
 )}
 {a.actionPlan && (
 <div style={{ background:`${theme.yellow}18`, border:`1px solid ${theme.yellow}44`, borderRadius:6, padding:"8px 12px", marginBottom:6 }}>
 <div style={{ fontSize:11, fontWeight:500, color:theme.yellow, marginBottom:3 }}> ACTION PLAN</div>
 <div style={{ fontSize:13, color:theme.text, lineHeight:1.6 }}>{a.actionPlan}</div>
 </div>
 )}
 <div style={{ fontSize:11, color:theme.muted, marginTop:4 }}>Diagnosed: {a.diagnosed}{a.notes ? ` . ${a.notes}` : ""}</div>
 </EntryCard>
 );
 })}

 {/* Nurse tip */}
 <div style={{ ...c.card, background:"linear-gradient(135deg,#faf8f5,#f5f0ea)", marginTop:8 }}>
 <div style={{ fontWeight:500, fontSize:13, marginBottom:8 }}> Nurse Tip -- Allergy Action Plans</div>
 <p style={{ margin:0, fontSize:13, lineHeight:1.8, color:theme.muted }}>
 Every child with a severe allergy should have a written <span style={{fontWeight:500}}>Allergy Action Plan</span> signed by their allergist or pediatrician. Share a copy with your child's school, daycare, and any caregivers. Make sure EpiPens are not expired and everyone who cares for your child knows how to use one.
 </p>
 </div>
 </>}

 {view==="tips" && <>
 <h2 style={{ fontWeight:400, fontFamily:"'Cormorant Garamond',serif", fontStyle:"italic", fontSize:30, marginBottom:16 }}>Nurse Tips</h2>
 <InfoBanner gradient="#faf8f5">A little something to think about today -- from one parent to another.</InfoBanner>
 {nurseTips.map((t,i) => (
 <div key={i} style={{ ...c.card, borderLeft:`3px solid ${theme.accent}` }}>
 <p style={{ margin:0, fontSize:13, lineHeight:1.9, color:theme.text, fontFamily:"'Inter',sans-serif", fontWeight:400 }}>{t.tip}</p>
 </div>
 ))}
 </>}
 </div>
 </>)}

 {/* MOM */}
 {mainTab==="mom" && (<>
 <div style={{ background:"#faf8f5", borderBottom:`1px solid ${theme.border}`, padding:"10px 20px" }}>
 {/* Always visible: Dashboard + Trends */}
 <div style={{ display:"flex", gap:4, marginBottom:8 }}>
 <button style={c.navBtn(momView==="momDashboard")} onClick={()=>setMomView("momDashboard")}>Dashboard</button>
 <button style={c.navBtn(momView==="momTrends")} onClick={()=>setMomView("momTrends")}>Trends</button>
 </div>
 {/* Grouped collapsible sections */}
 {[
 { label:"Feeding & Pumping", tabs:[{id:"feeding",label:"Feeding"},{id:"pumping",label:"Pumping"}] },
 { label:"Wellness", tabs:[{id:"hydration",label:"Hydration"},{id:"nutrition",label:"Nutrition"},{id:"cycle",label:"Cycle"},{id:"momHealthTab",label:"My Health"}] },
 { label:"Health Records", tabs:[{id:"momVitalsTab",label:"Vitals & Labs"},{id:"momMeds",label:"My Meds"},{id:"momAllergies",label:"Allergies"},{id:"momVisits",label:"My Visits"}] },
 { label:"Resources", tabs:[{id:"postpartum",label:"Postpartum"},{id:"reminders",label:"Reminders"},{id:"momTips",label:"Mom Tips"},{id:"reports",label:"Reports"}] },
 ].map(group => {
 const isActive = group.tabs.some(t => t.id === momView);
 return (
 <details key={group.label} open={isActive} style={{ marginBottom:4 }}>
 <summary style={{ fontSize:10, fontWeight:500, letterSpacing:"0.1em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif", color:isActive?theme.accent:theme.muted, cursor:"pointer", padding:"4px 0", listStyle:"none", display:"flex", alignItems:"center", justifyContent:"center", gap:6, textAlign:"center" }}>
 {group.label}
 <span style={{ fontSize:10, color:theme.muted }}>{isActive ? "â–²" : "â–¼"}</span>
 </summary>
 <div style={{ display:"flex", gap:4, flexWrap:"wrap", paddingTop:6, justifyContent:"center" }}>
 {group.tabs.map(t => (
 <button key={t.id} style={c.navBtn(momView===t.id)} onClick={()=>setMomView(t.id)}>{t.label}</button>
 ))}
 </div>
 </details>
  );
 })}
 </div>
 <div style={c.main}>
 {momView==="momDashboard" && <>
 <div style={{ marginBottom:24 }}><div style={{ fontSize:44, fontWeight:400, fontFamily:"'Cormorant Garamond',serif", fontStyle:"italic" }}>Mama</div><div style={{ color:theme.muted, fontSize:14 }}>You take care of everyone -- let's take care of you too.</div></div>
 <div style={c.statGrid}>
 <div style={c.stat(theme.accent )}><div style={{ ...c.statNum, color:theme.accent }}>{feedingSessions.length}</div><div style={c.statLabel}>Feeding Sessions</div></div>
 <div style={c.stat(theme.blue )}><div style={{ ...c.statNum, color:theme.blue }}>{totalCupsToday}</div><div style={c.statLabel}>Cups Today</div></div>
 <div style={c.stat(theme.green )}><div style={{ ...c.statNum, color:theme.green }}>{momMeds.filter(m=>m.active).length}</div><div style={c.statLabel}>Active Meds</div></div>
 <div style={c.stat(theme.purple )}><div style={{ ...c.statNum, color:theme.purple }}>{events.filter(e=>e.memberId==="mom"&&e.date>=today).length}</div><div style={c.statLabel}>Upcoming Appts</div></div>
 <div style={c.stat(theme.teal )}><div style={{ ...c.statNum, color:theme.teal }}>{cycles.length}</div><div style={c.statLabel}>Cycles Logged</div></div>
 <div style={c.stat(theme.orange )}><div style={{ ...c.statNum, color:theme.orange }}>{nutritionLog.length}</div><div style={c.statLabel}>Nutrition Logs</div></div>
 </div>
 <div style={c.card}>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:14 }}>
 <div style={c.sTitle}>Mama's Schedule</div>
 <button style={{ background:"none", border:"none", color:theme.accent, cursor:"pointer", fontSize:11, letterSpacing:"0.06em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif" }} onClick={()=>setMainTab("calendar")}>View All â†’</button>
 </div>
 {events.filter(e=>e.memberId==="mom"&&e.date>=today).length===0 ? (
 <div style={{ color:theme.muted, fontSize:13, fontFamily:"'Inter',sans-serif" }}>No upcoming appointments. <span style={{ color:theme.accent, cursor:"pointer" }} onClick={()=>setMainTab("calendar")}>Add one â†’</span></div>
 ) : (
 <div>
 {events.filter(e=>e.memberId==="mom"&&e.date>=today).sort((a,b)=>a.date.localeCompare(b.date)).slice(0,5).map((ev,i,arr)=>(
 <div key={ev.id} style={{ display:"flex", gap:12, padding:"10px 0", borderBottom:i<arr.length-1?`1px solid ${theme.border}`:"none", alignItems:"center" }}>
 <div style={{ width:40, flexShrink:0, textAlign:"center" }}>
 <div style={{ fontSize:18, fontWeight:300, fontFamily:"'Inter',sans-serif", color:MEMBER_COLORS[0], lineHeight:1 }}>{ev.date.slice(8)}</div>
 <div style={{ fontSize:9, color:theme.muted, textTransform:"uppercase", letterSpacing:"0.08em", fontFamily:"'Inter',sans-serif" }}>{["Jan","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov","Dec"][parseInt(ev.date.slice(5,7))-1]}</div>
 </div>
 <div style={{ width:3, height:36, borderRadius:999, background:MEMBER_COLORS[0], flexShrink:0 }} />
 <div style={{ flex:1 }}>
 <div style={{ fontSize:13, fontFamily:"'Inter',sans-serif", color:theme.text }}>{ev.title}</div>
 <div style={{ fontSize:11, color:theme.muted, marginTop:2 }}>{ev.time?formatTime(ev.time):""}{ev.location?" . "+ev.location:""}</div>
 </div>
 </div>
 ))}
 </div>
 )}
 </div>
 <div style={c.card}>
 <div style={c.sTitle}> Today's Water -- {totalCupsToday}/{waterGoal} cups</div>
 <div style={{ background:"#f3f6f8", borderRadius:999, height:14, overflow:"hidden", marginBottom:12 }}>
 <div style={{ width:`${waterPct}%`, background:`linear-gradient(90deg,${theme.blue},${theme.green})`, height:"100%", borderRadius:999, transition:"width 0.4s" }} />
 </div>
 <div style={{ display:"flex", gap:8 }}>{[1,2,4].map(n=><button key={n} style={c.smallBtn(theme.blue)} onClick={()=>quickAddWater(n)}>+{n} cup{n>1?"s":""}</button>)}</div>
 </div>
 </>}

 {momView==="momTrends" && <>
 <h2 style={{ margin:"0 0 16px", fontWeight:400, fontFamily:"'Cormorant Garamond',serif", fontStyle:"italic", fontSize:30 }}>Mama's Trends</h2>
 <InfoBanner gradient="#faf8f5">Your health patterns over time -- because taking care of yourself matters just as much.</InfoBanner>

 {/* Mood trend */}
 {momHealth.length >= 3 && (
 <div style={c.card}>
 <div style={c.sTitle}>Mood Over Time</div>
 <div style={{ display:"flex", gap:6, flexWrap:"wrap" }}>
 {[...momHealth].sort((a,b)=>a.date.localeCompare(b.date)).slice(-7).map((h,i)=>{
 const moodColors = { "Great":theme.green, "Good":theme.accent, "Okay":theme.yellow, "Low":theme.orange, "Struggling":theme.coral };
 const col = moodColors[h.mood] || theme.muted;
 return (
 <div key={i} style={{ flex:1, minWidth:40, background:`${col}12`, border:`1px solid ${col}28`, borderRadius:6, padding:"8px 4px", textAlign:"center" }}>
 <div style={{ fontSize:11, fontWeight:300, color:col, fontFamily:"'Inter',sans-serif" }}>{h.mood?.slice(0,4)||"--"}</div>
 <div style={{ fontSize:9, color:theme.muted, marginTop:2, fontFamily:"'Inter',sans-serif" }}>{h.date?.slice(5)||""}</div>
 </div>
 );
 })}
 </div>
 </div>
 )}

 {/* Sleep trend */}
 {momHealth.filter(h=>h.sleep).length >= 3 && (
 <div style={c.card}>
 <div style={c.sTitle}>Sleep Hours</div>
 {(() => {
 const logs = momHealth.filter(h=>h.sleep).slice(-7);
 const avg = (logs.reduce((a,b)=>a+(parseFloat(b.sleep)||0),0)/logs.length).toFixed(1);
 const max = Math.max(...logs.map(l=>parseFloat(l.sleep)||0));
 return (
 <div>
 <div style={{ fontSize:28, fontWeight:300, color:theme.purple, fontFamily:"'Inter',sans-serif", marginBottom:12 }}>{avg}<span style={{ fontSize:13, color:theme.muted }}> hrs avg</span></div>
 <div style={{ display:"flex", gap:4, alignItems:"flex-end", height:50 }}>
 {logs.map((h,i)=>{
 const hrs = parseFloat(h.sleep)||0;
 return (
 <div key={i} style={{ flex:1, display:"flex", flexDirection:"column", alignItems:"center", gap:3 }}>
 <div style={{ width:"100%", background:theme.purple, borderRadius:"2px 2px 0 0", height:`${max>0?(hrs/max)*40:0}px`, minHeight:2 }} />
 <div style={{ fontSize:8, color:theme.muted, fontFamily:"'Inter',sans-serif" }}>{h.date?.slice(8)}</div>
 </div>
 );
 })}
 </div>
 </div>
 );
 })()}
 </div>
 )}

 {/* Hydration trend */}
 {waterLog.length >= 3 && (
 <div style={c.card}>
 <div style={c.sTitle}>Hydration -- Last 7 Days</div>
 {(() => {
 const last7 = [...Array(7)].map((_,i)=>{
 const d = new Date(); d.setDate(d.getDate()-i);
 const ds = d.toISOString().slice(0,10);
 const cups = waterLog.filter(w=>w.date===ds).reduce((a,b)=>a+(b.cups||0),0);
 return { date:ds.slice(5), cups };
 }).reverse();
 const avg = (last7.reduce((a,b)=>a+b.cups,0)/7).toFixed(1);
 return (
 <div>
 <div style={{ fontSize:28, fontWeight:300, color:theme.blue, fontFamily:"'Inter',sans-serif", marginBottom:12 }}>{avg}<span style={{ fontSize:13, color:theme.muted }}> cups avg</span></div>
 <div style={{ display:"flex", gap:4, alignItems:"flex-end", height:50 }}>
 {last7.map((d,i)=>(
 <div key={i} style={{ flex:1, display:"flex", flexDirection:"column", alignItems:"center", gap:3 }}>
 <div style={{ width:"100%", background:d.cups>=13?theme.green:theme.blue, borderRadius:"2px 2px 0 0", height:`${Math.min((d.cups/13)*40,40)}px`, minHeight:2 }} />
 <div style={{ fontSize:8, color:theme.muted, fontFamily:"'Inter',sans-serif" }}>{d.date}</div>
 </div>
 ))}
 </div>
 </div>
 );
 })()}
 </div>
 )}

 {/* Feeding summary */}
 {feedingSessions.length >= 3 && (
 <div style={c.card}>
 <div style={c.sTitle}>Feeding Breakdown</div>
 {(() => {
 const types = {};
 feedingSessions.forEach(f=>{ types[f.type]=(types[f.type]||0)+1; });
 const total = feedingSessions.length;
 return Object.entries(types).map(([type,count])=>(
 <div key={type} style={{ marginBottom:10 }}>
 <div style={{ display:"flex", justifyContent:"space-between", marginBottom:3 }}>
 <div style={{ fontSize:12, fontFamily:"'Inter',sans-serif" }}>{type}</div>
 <div style={{ fontSize:12, color:theme.muted }}>{Math.round((count/total)*100)}%</div>
 </div>
 <div style={{ background:"#f0ebe4", borderRadius:999, height:5, overflow:"hidden" }}>
 <div style={{ width:`${(count/total)*100}%`, background:theme.accent, height:"100%", borderRadius:999 }} />
 </div>
 </div>
 ));
 })()}
 </div>
 )}

 {momHealth.length < 3 && waterLog.length < 3 && (
 <div style={{ ...c.card, textAlign:"center" }}>
 <div style={{ fontSize:22, fontWeight:400, fontFamily:"'Cormorant Garamond',serif", fontStyle:"italic", marginBottom:8 }}>Keep logging to see your trends</div>
 <div style={{ fontSize:13, color:theme.muted, fontFamily:"'Inter',sans-serif", lineHeight:1.8 }}>Log your mood, sleep, and waterLog daily and your trends will appear here automatically.</div>
 </div>
 )}
 </>}

 {momView==="reminders" && <>
 <h2 style={{ margin:"0 0 16px", fontWeight:400, fontFamily:"'Cormorant Garamond',serif", fontStyle:"italic", fontSize:30 }}>Smart Reminders</h2>
 <InfoBanner gradient="#faf8f5">Reminders are sent as push notifications on your device. Premium feature -- customize exactly what you want to be reminded about.</InfoBanner>

 {[
 { label:"Medication Reminders", desc:"Get notified when it's time for each medication -- for you and the kids.", color:theme.accent, toggle:true },
 { label:"Appointment Alerts", desc:"Reminder the day before and morning of every scheduled appointment.", color:theme.blue, toggle:true },
 { label:"Daily Water Check-in", desc:"A gentle nudge if you haven't logged your water goal by noon.", color:theme.teal, toggle:false },
 { label:"Vaccine Due Dates", desc:"Notified 2 weeks before an upcoming vaccine is due based on the schedule.", color:theme.green, toggle:true },
 { label:"Pump Session Reminders", desc:"Set recurring intervals to remind you to pump throughout the day.", color:theme.purple, toggle:false },
 { label:"Milestone Check-ins", desc:"Monthly reminder to check in on developmental milestones for each child.", color:theme.yellow, toggle:true },
 { label:"Postpartum Check-up", desc:"Reminder to book your 6-week postpartum visit if not already scheduled.", color:theme.orange, toggle:true },
 ].map((item,i)=>(
 <div key={i} style={{ ...c.card, display:"flex", justifyContent:"space-between", alignItems:"flex-start", gap:16 }}>
 <div style={{ flex:1 }}>
 <div style={{ fontSize:13, fontWeight:500, fontFamily:"'Inter',sans-serif", marginBottom:4, color:item.color }}>{item.label}</div>
 <div style={{ fontSize:12, color:theme.muted, lineHeight:1.7, fontFamily:"'Inter',sans-serif" }}>{item.desc}</div>
 </div>
 <div onClick={()=>{}} style={{ width:44, height:24, borderRadius:999, background:item.toggle?item.color:"#e8e2db", cursor:"pointer", position:"relative", flexShrink:0, transition:"background 0.2s" }}>
 <div style={{ width:18, height:18, borderRadius:"50%", background:"#fff", position:"absolute", top:3, left:item.toggle?23:3, transition:"left 0.2s", boxShadow:"0 1px 4px rgba(0,0,0,0.15)" }} />
 </div>
 </div>
 ))}

 <div style={{ ...c.card, background:`${theme.yellow}0a`, border:`1px solid ${theme.yellow}28` }}>
 <div style={{ fontSize:10, color:theme.muted, letterSpacing:"0.1em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif", marginBottom:8 }}>Coming in Version 2.0</div>
 <div style={{ fontSize:13, color:theme.text, lineHeight:1.8, fontFamily:"'Inter',sans-serif" }}>
 Push notifications, custom reminder times, snooze options, and caregiver notification sharing will be fully functional in the live app. Your developer will implement Firebase Cloud Messaging (FCM) for delivery.
 </div>
 </div>
 </>}

 {momView==="reports" && <>
 <h2 style={{ margin:"0 0 16px", fontWeight:400, fontFamily:"'Cormorant Garamond',serif", fontStyle:"italic", fontSize:30 }}>Health Reports</h2>
 <InfoBanner gradient="#faf8f5">Generate a PDF summary to bring to any appointment -- for you or your children. Premium feature.</InfoBanner>

 {/* Report types */}
 {[
 { title:"Child Health Summary", desc:"Full health record for any child -- symptoms, medications, vaccines, growth, vitals, allergies, and visit history. Perfect for a new pediatrician or specialist.", color:theme.accent, forKid:true },
 { title:"Vaccination Record", desc:"Complete vaccine history with dates and lot numbers. Formatted for school enrollment, travel, or a new provider.", color:theme.green, forKid:true },
 { title:"Growth Chart Report", desc:"Height, weight, and head circumference over time with a visual chart included.", color:theme.teal, forKid:true },
 { title:"Postpartum Health Summary", desc:"Your mood, sleep, pain, vitals, medications, and feeding logs in one document. Useful for your OB or midwife.", color:theme.purple, forKid:false },
 { title:"Feeding & Pumping Log", desc:"Detailed feeding session and pump history with totals and averages -- helpful for a lactation consultant visit.", color:theme.orange, forKid:false },
 { title:"Full Family Export", desc:"Everything -- all children and mama health data -- exported as a complete archive.", color:theme.blue, forKid:null },
 ].map((report,i)=>(
 <div key={i} style={{ ...c.card, cursor:"pointer" }}>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center" }}>
 <div style={{ flex:1 }}>
 <div style={{ fontSize:13, fontWeight:500, fontFamily:"'Inter',sans-serif", color:report.color, marginBottom:4 }}>{report.title}</div>
 <div style={{ fontSize:12, color:theme.muted, lineHeight:1.7, fontFamily:"'Inter',sans-serif" }}>{report.desc}</div>
 {report.forKid===true && <div style={{ fontSize:10, color:theme.accent, marginTop:6, letterSpacing:"0.06em", fontFamily:"'Inter',sans-serif", cursor:"pointer" }} onClick={()=>setMainTab("kids")}>Go to My Kids â†’ Reports tab â†’</div>}
 </div>
 <div style={{ marginLeft:16, padding:"8px 16px", borderRadius:4, background:`${report.color}12`, border:`1px solid ${report.color}33`, fontSize:11, fontWeight:500, letterSpacing:"0.06em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif", color:report.color, whiteSpace:"nowrap", flexShrink:0 }}>
 Export PDF
 </div>
 </div>
 </div>
 ))}

 <div style={{ ...c.card, background:`${theme.yellow}0a`, border:`1px solid ${theme.yellow}28` }}>
 <div style={{ fontSize:10, color:theme.muted, letterSpacing:"0.1em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif", marginBottom:8 }}>Coming in Version 2.0</div>
 <div style={{ fontSize:13, color:theme.text, lineHeight:1.8, fontFamily:"'Inter',sans-serif" }}>
 PDF generation will be fully functional in the live app using your real logged data. Your developer will implement server-side PDF rendering. Reports will be available to download, share, or email directly from the app.
 </div>
 </div>
 </>}

 {momView==="feeding" && <>
 <PageHeader title="Feeding Tracker" btnLabel="Log Session" onAdd={()=>openAdd("feedingSessions",F.momFeeding,"feedingSessions")} />
 <InfoBanner gradient="linear-gradient(135deg,#faf8f5,#f5f0ea)">
 Every feeding journey is valid -- breastfeeding, pumping, formula, or a combination. Log whatever works best for you and your baby. 
 </InfoBanner>

 {/* Breastfeeding Side Timer */}
 <BreastfeedingTimer onSave={(session) => setFeedingSessions(prev => [{ id:Date.now(), ...session }, ...prev])} />

 {/* Feeding summary stats */}
 <div style={c.statGrid}>
 <div style={c.stat(theme.accent)}>
 <div style={{ ...c.statNum, color:theme.accent }}>{feedingSessions.filter(f=>f.type==="Breastfeed").length}</div>
 <div style={c.statLabel}>Breastfeed</div>
 </div>
 <div style={c.stat(theme.blue)}>
 <div style={{ ...c.statNum, color:theme.blue }}>{feedingSessions.filter(f=>f.type==="Formula Bottle"||f.type==="Breast Milk Bottle"||f.type==="Combination").length}</div>
 <div style={c.statLabel}>Bottle Sessions</div>
 </div>
 <div style={c.stat(theme.green)}>
 <div style={{ ...c.statNum, color:theme.green }}>
 {feedingSessions.reduce((sum,f)=>sum+(parseFloat(f.oz)||0),0).toFixed(1)}
 </div>
 <div style={c.statLabel}>Total oz Logged</div>
 </div>
 <div style={c.stat(theme.purple)}>
 <div style={{ ...c.statNum, color:theme.purple }}>{feedingSessions.length}</div>
 <div style={c.statLabel}>Total Sessions</div>
 </div>
 </div>

 {/* Session log */}
 <div style={{ fontWeight:500, fontSize:15, margin:"8px 0 12px" }}> Recent Sessions</div>
 {feedingSessions.length===0 && <div style={{ color:theme.muted }}>No sessions logged yet.</div>}
 {[...feedingSessions].reverse().map(f=>{
 const isFormula = f.type==="Formula Bottle";
 const isPump = f.type==="Pump";
 const isBreast = f.type==="Breastfeed";
 const icon = isFormula?"": isPump?"": isBreast?"":"";
 const color = isFormula?theme.blue: isPump?theme.purple: isBreast?theme.accent: theme.green;
 return (
 <EntryCard openEdit={openEdit} setConfirmDelete={setConfirmDelete} c={c} key={f.id} item={f} dataKey="feedingSessions" label={f.type} fields={F.momFeeding}>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"flex-start", marginBottom:6 }}>
 <div style={{ fontWeight:500, fontSize:16 }}>{icon} {f.type}</div>
 <div style={{ display:"flex", gap:6, flexWrap:"wrap" }}>
 {f.oz && <span style={c.badge(color)}>{f.oz} oz</span>}
 {f.side && f.side!=="N/A" && <span style={c.badge(color)}>{f.side}</span>}
 </div>
 </div>
 <div style={{ fontSize:13, color:theme.muted, marginBottom:4 }}>
 {f.date} at {f.time}{f.duration ? ` . ${f.duration} mins` : ""}
 </div>
 {isFormula && f.formulaBrand && (
 <div style={{ fontSize:13, marginBottom:4 }}>
 <span style={c.badge(theme.blue)}> {f.formulaBrand}</span>
 </div>
 )}
 {f.notes && <div style={{ fontSize:13, color:theme.muted, marginTop:4 }}>{f.notes}</div>}
 </EntryCard>
 );
 })}
 </>}

 {momView==="pumping" && <>
 <PageHeader title="Pumping Tracker" />

 {/* Storage guidelines */}
 <div style={{ ...c.card, background:"linear-gradient(135deg,#e8f4ff,#f5eeff)", border:"none", marginBottom:16 }}>
 <div style={{ fontWeight:500, fontSize:14, marginBottom:10, color:theme.blue }}>CDC Breast Milk Storage Guidelines</div>
 <div style={{ display:"flex", flexWrap:"wrap", gap:8 }}>
 {[
 { label:"Room Temp", val:"Up to 4 hrs", color:theme.yellow },
 { label:"Fridge", val:"Up to 4 days", color:theme.blue },
 { label:"Freezer", val:"Up to 12 months",color:theme.purple },
 { label:"Deep Freeze",val:"Up to 12 months",color:theme.teal },
 ].map((g,i)=>(
 <div key={i} style={{ background:`${g.color}15`, border:`1px solid ${g.color}44`, borderRadius:6, padding:"8px 14px" }}>
 <div style={{ fontSize:11, color:theme.muted, fontWeight:500 }}>{g.label}</div>
 <div style={{ fontSize:14, fontWeight:500, color:g.color }}>{g.val}</div>
 </div>
 ))}
 </div>
 <div style={{ fontSize:11, color:theme.muted, marginTop:8 }}>Source: CDC . Always use oldest milk first (FIFO). Use within 24 hrs once thawed.</div>
 </div>

 {/* Inventory summary */}
 <div style={c.statGrid}>
 <div style={c.stat(theme.blue)}>
 <div style={{ ...c.statNum, color:theme.blue }}>{fridgeOz.toFixed(1)}<span style={{ fontSize:13 }}>oz</span></div>
 <div style={c.statLabel}> In Fridge</div>
 </div>
 <div style={c.stat(theme.purple)}>
 <div style={{ ...c.statNum, color:theme.purple }}>{freezerOz.toFixed(1)}<span style={{ fontSize:13 }}>oz</span></div>
 <div style={c.statLabel}> In Freezer</div>
 </div>
 <div style={c.stat(theme.green)}>
 <div style={{ ...c.statNum, color:theme.green }}>{totalAvail.toFixed(1)}<span style={{ fontSize:13 }}>oz</span></div>
 <div style={c.statLabel}>Total Available</div>
 </div>
 <div style={c.stat(theme.accent)}>
 <div style={{ ...c.statNum, color:theme.accent }}>{todayPumped.toFixed(1)}<span style={{ fontSize:13 }}>oz</span></div>
 <div style={c.statLabel}>Pumped Today</div>
 </div>
 </div>

 {/* Action buttons */}
 <div style={{ display:"flex", gap:10, marginBottom:16, flexWrap:"wrap" }}>
 <button style={c.btn(theme.accent)} onClick={()=>openAdd("pumpSessions",F.pumpSession,"pumpSessions")}>Log Pump Session</button>
 <button style={c.btn(theme.blue)} onClick={()=>openAdd("milkInventory",F.milkEntry,"milkInventory")}>Add Inventory</button>
 <button style={{ ...c.btn(theme.coral), flex:1 }} onClick={()=>setShowUseModal(true)}>Use Milk</button>
 </div>

 {/* Use milk modal */}
 {showUseModal && (
 <div style={c.overlay} onClick={()=>setShowUseModal(false)}>
 <div style={{ ...c.modalBox, maxWidth:380 }} onClick={e=>e.stopPropagation()}>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:20 }}>
 <h3 style={{ margin:0, fontWeight:500, fontSize:18 }}>Use Milk from Inventory</h3>
 <button onClick={()=>setShowUseModal(false)} style={{ background:"none", border:"none", color:theme.muted, cursor:"pointer", fontSize:20 }}></button>
 </div>
 <div style={{ marginBottom:8, fontSize:13, color:theme.muted, lineHeight:1.7 }}>
 Milk will be deducted automatically -- fridge first, then freezer, oldest first (FIFO).
 </div>
 <div style={{ ...c.card, background:`${theme.green}10`, border:`1px solid ${theme.green}33`, marginBottom:14 }}>
 <div style={{ fontSize:13, color:theme.muted }}>Total available</div>
 <div style={{ fontSize:24, fontWeight:500, color:theme.green }}>{totalAvail.toFixed(1)} oz</div>
 </div>
 <div style={{ marginBottom:14 }}>
 <label style={c.label}>How many oz to use?</label>
 <input style={c.input} type="number" placeholder="e.g. 4" value={useOz} onChange={e=>setUseOz(e.target.value)} />
 </div>
 <div style={{ marginBottom:20 }}>
 <label style={c.label}>Note (optional -- e.g. "at daycare" or "grandma's")</label>
 <input style={c.input} placeholder="e.g. Work day - left with nanny" value={useNote} onChange={e=>setUseNote(e.target.value)} />
 </div>
 {parseFloat(useOz) > totalAvail && (
 <div style={{ color:theme.coral, fontSize:13, marginBottom:10 }}> Not enough milk available ({totalAvail.toFixed(1)} oz total)</div>
 )}
 <div style={{ display:"flex", gap:10 }}>
 <button style={c.btn(theme.coral)} onClick={handleUse} disabled={!useOz || parseFloat(useOz)>totalAvail}>Deduct {useOz||"0"} oz</button>
 <button style={c.ghostBtn} onClick={()=>setShowUseModal(false)}>Cancel</button>
 </div>
 </div>
 </div>
 )}

 {/* Nurse tip */}
 <div style={{ ...c.card, background:"linear-gradient(135deg,#faf8f5,#f5f0ea)", border:"none", marginBottom:16 }}>
 <div style={{ fontWeight:500, fontSize:13, marginBottom:6 }}> Nurse Tip -- Pumping Schedule</div>
 <p style={{ margin:0, fontSize:13, lineHeight:1.8, color:theme.muted }}>
 Aim to pump as often as your baby feeds -- typically every 2-3 hours. Consistent pumping signals your body to maintain supply. Power pumping (pump 20 min, rest 10, pump 10, rest 10, pump 10) can help boost supply. Stay hydrated and add a feeding or pump session if supply dips.
 </p>
 </div>

 {/* Milk inventory */}
 <div style={{ fontWeight:500, fontSize:15, margin:"8px 0 12px" }}>Milk Inventory</div>
 {milkInventory.filter(m=>!m.used).length===0 && <div style={{ color:theme.muted, marginBottom:16 }}>No milk in inventory. Add a pump session or log inventory manually.</div>}
 {milkInventory.filter(m=>!m.used).sort((a,b)=>{
 if (a.stored==="Fridge" && b.stored==="Freezer") return -1;
 if (a.stored==="Freezer" && b.stored==="Fridge") return 1;
 return new Date(a.pumped)-new Date(b.pumped);
 }).map(item=>{
 const expDate = new Date(item.expires);
 const daysLeft = Math.ceil((expDate-new Date())/(1000*60*60*24));
 const expColor = daysLeft<=1?theme.coral:daysLeft<=3?theme.yellow:theme.green;
 return (
 <EntryCard openEdit={openEdit} setConfirmDelete={setConfirmDelete} c={c} key={item.id} item={item} dataKey="milkInventory" label={item.label} fields={F.milkEntry}>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:6 }}>
 <div style={{ fontWeight:500, fontSize:16 }}>
 {item.stored==="Fridge"?"":""} {item.label}
 </div>
 <div style={{ display:"flex", gap:6, flexWrap:"wrap" }}>
 <span style={c.badge(item.stored==="Fridge"?theme.blue:theme.purple)}>{item.stored}</span>
 <span style={c.badge(theme.accent)}>{item.oz} oz</span>
 </div>
 </div>
 <div style={{ fontSize:13, color:theme.muted }}>Pumped: {item.pumped}</div>
 <div style={{ fontSize:13, marginTop:4 }}>
 <span style={{ color:expColor, fontWeight:500 }}>
 {daysLeft<=0 ? " Expired" : daysLeft===1 ? " Use today" : `Use by: ${item.expires} (${daysLeft} days)`}
 </span>
 </div>
 </EntryCard>
 );
 })}

 {/* Recently used */}
 {milkInventory.filter(m=>m.used).length > 0 && <>
 <div style={{ fontWeight:500, fontSize:15, margin:"16px 0 12px", color:theme.muted }}>Recently Used</div>
 {milkInventory.filter(m=>m.used).slice(-3).map(item=>(
 <div key={item.id} style={{ ...c.card, opacity:0.7 }}>
 <div style={{ display:"flex", justifyContent:"space-between" }}>
 <div style={{ fontWeight:500, color:theme.muted }}> {item.label} -- {item.oz} oz</div>
 <span style={c.badge(theme.muted)}>Used {item.usedDate||""}</span>
 </div>
 {item.usedNote && <div style={{ fontSize:12, color:theme.muted, marginTop:4 }}>{item.usedNote}</div>}
 </div>
 ))}
 </>}

 {/* Pump session log */}
 <div style={{ fontWeight:500, fontSize:15, margin:"16px 0 12px" }}>Pump Session Log</div>
 {pumpSessions.length===0 && <div style={{ color:theme.muted }}>No sessions logged yet.</div>}
 {[...pumpSessions].reverse().map(s=>(
 <EntryCard openEdit={openEdit} setConfirmDelete={setConfirmDelete} c={c} key={s.id} item={s} dataKey="pumpSessions" label={`${s.date} -- ${s.totalOz}oz`} fields={F.pumpSession}>
 <div style={{ display:"flex", justifyContent:"space-between", marginBottom:6 }}>
 <div style={{ fontWeight:500 }}> {s.date} at {s.time}</div>
 <span style={c.badge(theme.accent)}>{s.totalOz} oz total</span>
 </div>
 <div style={{ display:"flex", gap:16, marginBottom:4 }}>
 <div style={{ fontSize:13 }}> Left: <span style={{fontWeight:500}}>{s.leftOz} oz</span></div>
 <div style={{ fontSize:13 }}> Right: <span style={{fontWeight:500}}>{s.rightOz} oz</span></div>
 <div style={{ fontSize:13, color:theme.muted }}> {s.duration} min</div>
 </div>
 <div style={{ display:"flex", gap:8, flexWrap:"wrap" }}>
 <span style={c.badge(s.stored==="Fridge"?theme.blue:s.stored==="Freezer"?theme.purple:theme.green)}>{s.stored}</span>
 {s.bagLabel && <span style={c.badge(theme.muted)}> {s.bagLabel}</span>}
 </div>
 {s.notes && <div style={{ fontSize:13, color:theme.muted, marginTop:6 }}>{s.notes}</div>}
 </EntryCard>
 ))}
 </>}

 {momView==="hydration" && <>
 <PageHeader title="Hydration Tracker" btnLabel="Log Water" btnColor={theme.blue} onAdd={()=>openAdd("waterLog",F.water,"waterLog")} />
 <div style={c.card}>
 <div style={c.sTitle}>Today -- {totalCupsToday}/{waterGoal} cups</div>
 <div style={{ background:"#f3f6f8", borderRadius:999, height:18, overflow:"hidden", marginBottom:14 }}>
 <div style={{ width:`${waterPct}%`, background:`linear-gradient(90deg,${theme.blue},${theme.green})`, height:"100%", borderRadius:999, transition:"width 0.4s" }} />
 </div>
 <div style={{ display:"flex", gap:8, flexWrap:"wrap" }}>{[1,2,4,8].map(n=><button key={n} style={c.smallBtn(theme.blue)} onClick={()=>quickAddWater(n)}>+{n} cup{n>1?"s":""}</button>)}</div>
 {waterPct>=100&&<div style={{ marginTop:12, fontWeight:500, color:theme.green }}> Goal reached! Great job, mama!</div>}
 </div>
 <div style={c.card}>
 <div style={c.sTitle}>Log History</div>
 {[...waterLog].reverse().map(w=>(
 <EntryCard openEdit={openEdit} setConfirmDelete={setConfirmDelete} c={c} key={w.id} item={w} dataKey="waterLog" label={`${w.cups} cups`} fields={F.water}>
 <div style={{ display:"flex", justifyContent:"space-between" }}><div style={{ fontWeight:500 }}> {w.cups} cup{w.cups>1?"s":""}</div><div style={{ fontSize:13, color:theme.muted }}>{w.date} . {w.time}</div></div>
 </EntryCard>
 ))}
 </div>
 </>}

 {momView==="nutrition" && <>
 <PageHeader title="Nutrition Log" btnLabel="Log Meal" btnColor={theme.green} onAdd={()=>openAdd("nutritionLog",F.nutrition,"nutritionLog")} />
 <InfoBanner gradient="linear-gradient(135deg,#f0fff8,#fffbea)">Focus on protein, iron, and calcium -- especially important postpartum and while breastfeeding.</InfoBanner>
 {[...nutritionLog].reverse().map(n=>(
 <EntryCard openEdit={openEdit} setConfirmDelete={setConfirmDelete} c={c} key={n.id} item={n} dataKey="nutritionLog" label={n.meal} fields={F.nutrition}>
 <div style={{ display:"flex", justifyContent:"space-between", marginBottom:8 }}><div style={{ fontWeight:500 }}> {n.meal}</div><div style={{ fontSize:13, color:theme.muted }}>{n.date}</div></div>
 <div style={{ fontSize:14, marginBottom:10 }}>{n.foods}</div>
 <div style={{ display:"flex", gap:8, flexWrap:"wrap" }}>
 {n.protein==="Yes"&&<span style={c.badge(theme.green)}> Protein</span>}
 {n.iron==="Yes" &&<span style={c.badge(theme.coral)}> Iron</span>}
 {n.calcium==="Yes"&&<span style={c.badge(theme.blue)}> Calcium</span>}
 </div>
 </EntryCard>
 ))}
 </>}

 {momView==="cycle" && <>
 <PageHeader title="Cycle Tracker" btnLabel="Log Cycle" onAdd={()=>openAdd("cycles",F.cycle,"cycles")} />
 <InfoBanner gradient="linear-gradient(135deg,#f5f0ea,#ede8e0)">Postpartum periods can be irregular -- tracking helps you know your new normal.</InfoBanner>
 {cycles.length===0&&<div style={{ color:theme.muted }}>No cycles logged yet.</div>}
 {[...cycles].reverse().map(cyc=>(
 <EntryCard openEdit={openEdit} setConfirmDelete={setConfirmDelete} c={c} key={cyc.id} item={cyc} dataKey="cycles" label="Cycle" fields={F.cycle}>
 <div style={{ display:"flex", justifyContent:"space-between", marginBottom:8 }}><div style={{ fontWeight:500 }}> Cycle</div><span style={c.badge(flowColor(cyc.flow))}>{cyc.flow} Flow</span></div>
 <div style={{ fontSize:13, color:theme.muted }}>Start: {cyc.startDate} . End: {cyc.endDate||"Ongoing"}</div>
 {cyc.symptoms&&<div style={{ fontSize:13, marginTop:6 }}>Symptoms: {cyc.symptoms}</div>}
 </EntryCard>
 ))}
 </>}

 {momView==="momVitalsTab" && <>
 <PageHeader title=" My Vitals & Labs" btnLabel="+ Log Vitals" btnColor={theme.coral} onAdd={()=>openAdd("momVitals",F.momVital,"momVitals")} />
 <div style={{ marginBottom:16 }}><button style={c.smallBtn(theme.blue)} onClick={()=>openAdd("momLabs",F.momLab,"momLabs")}>Add Lab Result</button></div>
 <div style={c.sTitle}>Vital Signs</div>
 {momVitals.length===0&&<div style={{ color:theme.muted, marginBottom:16 }}>No vitals logged yet.</div>}
 {momVitals.map(v=><VitalsCard key={v.id} vital={v} dataKey="momVitals" fields={F.momVital} />)}
 <div style={c.sTitle}>Lab Results</div>
 {momLabs.length===0&&<div style={{ color:theme.muted }}>No labs logged yet.</div>}
 {momLabs.map(l=><LabCard key={l.id} lab={l} dataKey="momLabs" fields={F.momLab} />)}
 </>}

 {momView==="momMeds" && <>
 <PageHeader title="My Medications" btnLabel="+ Add Med" onAdd={()=>openAdd("momMeds",F.momMed,"momMeds")} />
 <InfoBanner>Track your postpartum vitamins, supplements, and prescriptions.</InfoBanner>
 {momMeds.map(m=>(
 <EntryCard openEdit={openEdit} setConfirmDelete={setConfirmDelete} c={c} key={m.id} item={m} dataKey="momMeds" label={m.name} fields={F.momMed}>
 <div style={{ display:"flex", justifyContent:"space-between", marginBottom:6 }}><div style={{ fontWeight:500 }}> {m.name}</div><span style={c.badge(m.active?theme.green:theme.muted)}>{m.active?"Active":"Inactive"}</span></div>
 <div style={{ fontSize:13, color:theme.muted }}>Dose: {m.dose} . {m.freq} . Started {m.startDate}</div>
 </EntryCard>
 ))}
 </>}

 {momView==="momVisits" && <>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:16, flexWrap:"wrap", gap:10 }}>
 <h2 style={{ margin:0, fontWeight:400, fontFamily:"'Cormorant Garamond',serif", fontStyle:"italic", fontSize:30 }}>My Visits</h2>
 <div style={{ display:"flex", gap:8 }}>
 <button style={{ ...c.btn(theme.teal) }} onClick={()=>setShowMamaScanner(true)}>Scan Summary</button>
 <button style={c.btn()} onClick={()=>openAdd("momVisits",F.visit,"momVisits")}>Add Visit</button>
 </div>
 </div>
 <InfoBanner gradient="#faf8f5">Keep track of your own appointments -- OB, midwife, therapist, specialist, or any provider.</InfoBanner>
 {showMamaScanner && (
 <VisitScanner
 kid={{ name:"Mama", id:"mom" }}
 onSave={(data)=>{ setMomVisits(prev=>[...prev,{id:Date.now(),...data}]); setShowMamaScanner(false); }}
 onClose={()=>setShowMamaScanner(false)}
 />
 )}
 {momVisits.length===0 && !showMamaScanner && <div style={{ color:theme.muted, fontSize:13 }}>No visits logged yet.</div>}
 {[...momVisits].reverse().map(v=>(
 <EntryCard openEdit={openEdit} setConfirmDelete={setConfirmDelete} c={c} key={v.id} item={v} dataKey="momVisits" label={v.reason} fields={F.visit}>
 <div style={{ fontWeight:500, fontSize:13, marginBottom:4, fontFamily:"'Inter',sans-serif" }}>{v.reason}</div>
 <div style={{ fontSize:12, color:theme.muted }}>{v.date}{v.doctor?" . "+v.doctor:""}{v.clinic?" . "+v.clinic:""}</div>
 {v.diagnosis && <div style={{ fontSize:12, marginTop:6 }}><span style={{ color:theme.muted, letterSpacing:"0.04em", textTransform:"uppercase", fontSize:10 }}>Diagnosis </span>{v.diagnosis}</div>}
 {v.followUp && <div style={{ fontSize:12, marginTop:4 }}><span style={{ color:theme.muted, letterSpacing:"0.04em", textTransform:"uppercase", fontSize:10 }}>Follow-up </span>{v.followUp}</div>}
 {v.notes && <div style={{ fontSize:13, color:theme.muted, marginTop:6, fontStyle:"italic", fontFamily:"'Cormorant Garamond',serif" }}>{v.notes}</div>}
 </EntryCard>
 ))}
 </>}

 {momView==="momHealthTab" && <>
 <PageHeader title="My Health" btnLabel="Log Today" btnColor={theme.green} onAdd={()=>openAdd("momHealth",F.momHealth,"momHealth")} />
 <InfoBanner gradient="linear-gradient(135deg,#f3f7f5,#f0f5f7)">Track mood, sleep, and pain to see patterns and advocate for yourself.</InfoBanner>
 {[...momHealth].reverse().map(h=>(
 <EntryCard openEdit={openEdit} setConfirmDelete={setConfirmDelete} c={c} key={h.id} item={h} dataKey="momHealth" label={`Health ${h.date}`} fields={F.momHealth}>
 <div style={{ display:"flex", justifyContent:"space-between", marginBottom:12 }}><div style={{ fontSize:13, color:theme.muted }}>{h.date}</div><span style={c.badge(moodColor(h.mood))}>{h.mood}</span></div>
 <div style={{ display:"flex", gap:28 }}>
 <div><div style={{ fontSize:22, fontWeight:500, color:theme.blue }}>{h.sleep}h</div><div style={{ fontSize:11, color:theme.muted }}>Sleep</div></div>
 <div><div style={{ fontSize:22, fontWeight:500, color:theme.coral }}>{h.painLevel}/10</div><div style={{ fontSize:11, color:theme.muted }}>Pain</div></div>
 </div>
 {h.notes&&<div style={{ fontSize:14, marginTop:10 }}>{h.notes}</div>}
 </EntryCard>
 ))}
 </>}

 {momView==="postpartum" && <>
 <h2 style={{ fontWeight:400, fontFamily:"'Cormorant Garamond',serif", fontStyle:"italic", fontSize:30, marginBottom:16 }}>Postpartum Care</h2>
 <InfoBanner gradient="#faf8f5">A guide through the fourth trimester -- your physical recovery, mental health, and the science behind what your body is going through.</InfoBanner>

 {/* PPD */}
 <div style={{ background:"#ffffff", border:"1px solid #e8e2db", borderLeft:"3px solid #b5836a", borderRadius:6, padding:20, marginBottom:12, cursor:"pointer" }} onClick={()=>setPpSection(ppSection==="ppd"?null:"ppd")}>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center" }}>
 <div>
 <div style={{ fontSize:13, fontWeight:500, color:"#b5836a", fontFamily:"'Inter',sans-serif", marginBottom:2 }}>Postpartum Depression (PPD)</div>
 <div style={{ fontSize:11, color:"#8a8480", fontFamily:"'Inter',sans-serif" }}>Affects 1 in 7 mothers -- not your fault, highly treatable.</div>
 </div>
 <div style={{ fontSize:12, color:"#8a8480" }}>{ppSection==="ppd"?"â–²":"â–¼"}</div>
 </div>
 {ppSection==="ppd" && (
 <div style={{ marginTop:14, borderTop:"1px solid #e8e2db", paddingTop:14 }}>
 <p style={{ margin:"0 0 12px", fontSize:13, lineHeight:1.8, color:"#1a1a1a", fontFamily:"'Inter',sans-serif" }}>PPD is caused by a rapid drop in hormones after birth. It is a medical condition with a biological cause -- not weakness -- and it is highly treatable.</p>
 <div style={{ display:"flex", gap:10, marginBottom:12, flexWrap:"wrap" }}>
 <div style={{ flex:1, minWidth:160, background:"#faf8f5", borderRadius:6, padding:12 }}>
 <div style={{ fontSize:11, color:"#c9a96e", fontWeight:500, marginBottom:6, fontFamily:"'Inter',sans-serif" }}>Baby Blues (Normal)</div>
 {["Tearfulness, mood swings","Feeling overwhelmed","Irritability","Resolves within 2 weeks"].map((s,i)=><div key={i} style={{ fontSize:12, color:"#1a1a1a", padding:"3px 0", borderBottom:"1px solid #e8e2db" }}>â€¢ {s}</div>)}
 </div>
 <div style={{ flex:1, minWidth:160, background:"#faf8f5", borderRadius:6, padding:12 }}>
 <div style={{ fontSize:11, color:"#b5836a", fontWeight:500, marginBottom:6, fontFamily:"'Inter',sans-serif" }}>PPD (Seek help)</div>
 {["Persistent sadness beyond 2 weeks","Feeling disconnected from baby","Loss of interest in things you loved","Feelings of hopelessness","Difficulty bonding"].map((s,i)=><div key={i} style={{ fontSize:12, color:"#1a1a1a", padding:"3px 0", borderBottom:"1px solid #e8e2db" }}>â€¢ {s}</div>)}
 </div>
 </div>
 <div style={{ fontSize:11, color:"#c0614a", fontStyle:"italic", marginBottom:12, fontFamily:"'Cormorant Garamond',serif" }}>If you are having thoughts of harming yourself or your baby, call or text 988 or go to your nearest ER immediately.</div>
 {[{t:"Therapy",d:"CBT and Interpersonal Therapy are highly effective. Many therapists offer telehealth."},{t:"Medication",d:"SSRIs are safe for most breastfeeding moms and very effective."},{t:"Support groups",d:"PSI offers free online groups. Finding your people is powerful."},{t:"Sleep and support",d:"Ask for help so you can rest -- this is medical, not laziness."}].map((item,i)=>(
 <div key={i} style={{ padding:"8px 12px", background:"rgba(181,131,106,0.08)", borderRadius:6, marginBottom:6 }}>
 <div style={{ fontSize:12, fontWeight:500, fontFamily:"'Inter',sans-serif" }}>{item.t}</div>
 <div style={{ fontSize:12, color:"#8a8480", lineHeight:1.6, marginTop:2 }}>{item.d}</div>
 </div>
 ))}
 <div style={{ display:"flex", flexDirection:"column", gap:6, marginTop:12 }}>
 {[{name:"Postpartum Support International",contact:"1-800-944-4773",color:"#b5836a"},{name:"988 Suicide and Crisis Lifeline",contact:"Call or text 988 -- 24/7",color:"#c0614a"},{name:"SAMHSA Helpline",contact:"1-800-662-4357 -- free, confidential",color:"#7a96a8"}].map((r,i)=>(
 <div key={i} style={{ padding:"8px 12px", background:r.color+"10", border:"1px solid "+r.color+"33", borderRadius:6 }}>
 <div style={{ fontSize:12, fontWeight:500, color:r.color, fontFamily:"'Inter',sans-serif" }}>{r.name}</div>
 <div style={{ fontSize:11, color:"#8a8480", marginTop:2, fontFamily:"'Inter',sans-serif" }}>{r.contact}</div>
 </div>
 ))}
 </div>
 </div>
 )}
 </div>

 {/* PPA */}
 <div style={{ background:"#ffffff", border:"1px solid #e8e2db", borderLeft:"3px solid #8f8aa0", borderRadius:6, padding:20, marginBottom:12, cursor:"pointer" }} onClick={()=>setPpSection(ppSection==="ppa"?null:"ppa")}>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center" }}>
 <div>
 <div style={{ fontSize:13, fontWeight:500, color:"#8f8aa0", fontFamily:"'Inter',sans-serif", marginBottom:2 }}>Postpartum Anxiety (PPA)</div>
 <div style={{ fontSize:11, color:"#8a8480", fontFamily:"'Inter',sans-serif" }}>Affects 1 in 5 mothers -- often goes unrecognized.</div>
 </div>
 <div style={{ fontSize:12, color:"#8a8480" }}>{ppSection==="ppa"?"â–²":"â–¼"}</div>
 </div>
 {ppSection==="ppa" && (
 <div style={{ marginTop:14, borderTop:"1px solid #e8e2db", paddingTop:14 }}>
 <p style={{ margin:"0 0 12px", fontSize:13, lineHeight:1.8, color:"#1a1a1a", fontFamily:"'Inter',sans-serif" }}>The postpartum brain is wired for hypervigilance to protect a newborn. When amplified by hormonal changes and sleep deprivation, it can spiral into anxiety that is disproportionate and debilitating. PPA is common, rarely discussed, and very treatable.</p>
 {["Constant worry that something bad will happen to your baby","Racing thoughts -- especially at night","Physical symptoms: racing heart, shallow breathing","Difficulty sleeping even when baby sleeps","Feeling on edge, irritable, or unable to relax","Intrusive thoughts that pop in unwanted*"].map((s,i)=>(
 <div key={i} style={{ fontSize:12, color:"#1a1a1a", padding:"6px 10px", background:"rgba(143,138,160,0.08)", borderRadius:6, marginBottom:4 }}>â€¢ {s}</div>
 ))}
 <div style={{ fontSize:11, color:"#8a8480", fontStyle:"italic", margin:"8px 0 12px", fontFamily:"'Cormorant Garamond',serif" }}>* Intrusive thoughts are involuntary and extremely common in new moms. They do not mean you are dangerous. Tell your provider.</div>
 {[{t:"Therapy (CBT)",d:"Gold standard for anxiety. Helps rewire thought patterns driving the spiral."},{t:"Mindfulness and breathwork",d:"Even 5 minutes of slow breathing lowers cortisol measurably."},{t:"Medication",d:"SSRIs and buspirone are safe for breastfeeding. Your OB can prescribe."},{t:"Sleep prioritization",d:"Sleep deprivation directly amplifies anxiety. Even short windows help."}].map((item,i)=>(
 <div key={i} style={{ padding:"8px 12px", background:"rgba(143,138,160,0.08)", borderRadius:6, marginBottom:6 }}>
 <div style={{ fontSize:12, fontWeight:500, fontFamily:"'Inter',sans-serif" }}>{item.t}</div>
 <div style={{ fontSize:12, color:"#8a8480", lineHeight:1.6, marginTop:2 }}>{item.d}</div>
 </div>
 ))}
 </div>
 )}
 </div>

 {/* Note From Your Nurse */}
 <div style={{ background:"#ffffff", border:"1px solid #e8e2db", borderLeft:"3px solid #6a9e96", borderRadius:6, padding:20, marginBottom:12, cursor:"pointer" }} onClick={()=>setPpSection(ppSection==="note"?null:"note")}>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center" }}>
 <div>
 <div style={{ fontSize:13, fontWeight:500, color:"#6a9e96", fontFamily:"'Inter',sans-serif", marginBottom:2 }}>A Note From Your Nurse</div>
 <div style={{ fontSize:11, color:"#8a8480", fontFamily:"'Inter',sans-serif" }}>What the fourth trimester really looks like.</div>
 </div>
 <div style={{ fontSize:12, color:"#8a8480" }}>{ppSection==="note"?"â–²":"â–¼"}</div>
 </div>
 {ppSection==="note" && (
 <div style={{ marginTop:14, borderTop:"1px solid #e8e2db", paddingTop:14 }}>
 <p style={{ margin:0, fontSize:15, lineHeight:1.9, color:"#1a1a1a", fontFamily:"'Cormorant Garamond',serif", fontStyle:"italic" }}>As a nurse and a mom, I want you to know: reaching out for help is the bravest thing you can do for your baby. You cannot pour from an empty cup. PPD and PPA are not character flaws -- they are medical conditions that respond beautifully to treatment. The moms who ask for help are the strongest moms in the room. If something feels off, trust your gut and call your provider today.</p>
 </div>
 )}
 </div>

 {/* Fourth Trimester Checklist */}
 <div style={{ background:"#ffffff", border:"1px solid #e8e2db", borderLeft:"3px solid #7a9e87", borderRadius:6, padding:20, marginBottom:12, cursor:"pointer" }} onClick={()=>setPpSection(ppSection==="checklist"?null:"checklist")}>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center" }}>
 <div>
 <div style={{ fontSize:13, fontWeight:500, color:"#7a9e87", fontFamily:"'Inter',sans-serif", marginBottom:2 }}>Fourth Trimester Checklist</div>
 <div style={{ fontSize:11, color:"#8a8480", fontFamily:"'Inter',sans-serif" }}>Week by week recovery guide.</div>
 </div>
 <div style={{ fontSize:12, color:"#8a8480" }}>{ppSection==="checklist"?"â–²":"â–¼"}</div>
 </div>
 {ppSection==="checklist" && (
 <div style={{ marginTop:14, borderTop:"1px solid #e8e2db", paddingTop:14 }}>
 {postpartumChecklist.map(sec=>{
 const doneCount=sec.items.filter(item=>checklistDone[sec.category+"||"+item]).length;
 return (
 <div key={sec.category} style={{ marginBottom:16 }}>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:8 }}>
 <div style={{ fontSize:10, fontWeight:500, letterSpacing:"0.08em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif", color:"#8a8480" }}>{sec.category}</div>
 <div style={{ fontSize:10, color:doneCount===sec.items.length?"#7a9e87":"#b5836a", fontFamily:"'Inter',sans-serif" }}>{doneCount}/{sec.items.length}</div>
 </div>
 <div style={{ background:"#e8e2db", borderRadius:999, height:4, overflow:"hidden", marginBottom:8 }}>
 <div style={{ width:(sec.items.length?Math.round((doneCount/sec.items.length)*100):0)+"%", background:"#7a9e87", height:"100%", borderRadius:999, transition:"width 0.4s" }} />
 </div>
 {sec.items.map(item=>{
 const done=checklistDone[sec.category+"||"+item];
 return (
 <div key={item} style={{ display:"flex", gap:10, alignItems:"flex-start", padding:"8px 0", borderBottom:"1px solid #e8e2db", cursor:"pointer" }} onClick={e=>{e.stopPropagation();toggleChecklist(sec.category,item);}}>
 <div style={{ width:18, height:18, borderRadius:3, border:"1px solid "+(done?"#7a9e87":"#e8e2db"), background:done?"#7a9e87":"transparent", display:"flex", alignItems:"center", justifyContent:"center", flexShrink:0, marginTop:1 }}>
 {done && <span style={{ fontSize:10, color:"#fff" }}>âœ“</span>}
 </div>
 <div style={{ fontSize:13, color:done?"#8a8480":"#1a1a1a", textDecoration:done?"line-through":"none", lineHeight:1.5, fontFamily:"'Inter',sans-serif" }}>{item}</div>
 </div>
 );
 })}
 </div>
 );
 })}
 </div>
 )}
 </div>
 </>}

 {momView==="momAllergies" && <>
 <PageHeader title="My Allergies" btnLabel="Add Allergy" btnColor={theme.coral} onAdd={()=>openAdd("momAllergies",F.momAllergy,"momAllergies")} />

 <div style={{ ...c.card, background:"linear-gradient(135deg,#fdf6f4,#faf8f5)", borderLeft:`4px solid ${theme.coral}`, marginBottom:16 }}>
 <div style={{ fontWeight:500, fontSize:14, color:theme.coral, marginBottom:6 }}>Important</div>
 <p style={{ margin:0, fontSize:13, lineHeight:1.7, color:theme.text }}>
 Share this list with every healthcare provider at every visit -- including dentists, urgent care, and the ER. Wear a medical alert bracelet if you have a severe allergy. In an emergency, call <span style={{fontWeight:500}}>911</span>.
 </p>
 </div>

 <div style={{ display:"flex", gap:8, flexWrap:"wrap", marginBottom:16 }}>
 {[{ label:"Mild -- Local reaction", color:theme.green },{ label:"Moderate -- Widespread reaction", color:theme.yellow },{ label:"Severe -- Anaphylaxis Risk", color:theme.coral }].map((s,i)=>(
 <span key={i} style={{ ...c.badge(s.color), fontSize:11 }}>{s.label}</span>
 ))}
 </div>

 {momAllergies.length===0 && (
 <div style={{ ...c.card, textAlign:"center", color:theme.muted, padding:32 }}>
 <div style={{ fontSize:36, marginBottom:8 }}></div>
 <div style={{ fontWeight:500 }}>No allergies recorded</div>
 <div style={{ fontSize:13, marginTop:4 }}>Tap "Add Allergy" to log one</div>
 </div>
 )}

 {momAllergies.map(a => {
 const sevColor = a.severity?.includes("Severe") ? theme.coral : a.severity==="Moderate" ? theme.yellow : theme.green;
 return (
 <EntryCard openEdit={openEdit} setConfirmDelete={setConfirmDelete} c={c} key={a.id} item={a} dataKey="momAllergies" label={a.allergen} fields={F.momAllergy}>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"flex-start", marginBottom:8, flexWrap:"wrap", gap:6 }}>
 <div style={{ fontWeight:500, fontSize:17 }}> {a.allergen}</div>
 <div style={{ display:"flex", gap:6, flexWrap:"wrap" }}>
 <span style={c.badge(theme.blue)}>{a.category}</span>
 <span style={c.badge(sevColor)}>{a.severity}</span>
 </div>
 </div>
 {a.reaction && (
 <div style={{ fontSize:13, marginBottom:6 }}>
 <span style={{ fontWeight:500 }}>Reaction: </span>
 <span style={{ color:theme.muted }}>{a.reaction}</span>
 </div>
 )}
 {a.epiPen==="Yes" && (
 <div style={{ display:"inline-flex", alignItems:"center", gap:6, background:`${theme.coral}15`, border:`1px solid ${theme.coral}44`, borderRadius:999, padding:"4px 12px", marginBottom:8 }}>
 <span style={{ fontSize:14 }}></span>
 <span style={{ fontSize:12, fontWeight:500, color:theme.coral }}>EpiPen Prescribed</span>
 </div>
 )}
 {a.actionPlan && (
 <div style={{ background:`${theme.yellow}18`, border:`1px solid ${theme.yellow}44`, borderRadius:6, padding:"8px 12px", marginBottom:6 }}>
 <div style={{ fontSize:11, fontWeight:500, color:theme.yellow, marginBottom:3 }}> ACTION PLAN</div>
 <div style={{ fontSize:13, color:theme.text, lineHeight:1.6 }}>{a.actionPlan}</div>
 </div>
 )}
 <div style={{ fontSize:11, color:theme.muted, marginTop:4 }}>Diagnosed: {a.diagnosed}{a.notes ? ` . ${a.notes}` : ""}</div>
 </EntryCard>
 );
 })}

 <div style={{ ...c.card, background:"linear-gradient(135deg,#faf8f5,#f5f0ea)", marginTop:8 }}>
 <div style={{ fontWeight:500, fontSize:13, marginBottom:8 }}> Nurse Tip</div>
 <p style={{ margin:0, fontSize:13, lineHeight:1.8, color:theme.muted }}>
 Always carry two EpiPens if prescribed -- reactions can be biphasic, meaning a second wave can occur 1-8 hours later. Never rely on antihistamines alone for a severe reaction. After using an EpiPen, go to the ER immediately even if symptoms improve.
 </p>
 </div>
 </>}

 {momView==="momTips" && <>
 {/* Mom Community Section */}
 <div style={{ marginBottom:16, textAlign:"center" }}>
 <div style={{ fontWeight:400, fontFamily:"'Cormorant Garamond',serif", fontStyle:"italic", fontSize:32, marginBottom:8 }}>Find Your Village</div>
 <div style={{ fontSize:12, color:theme.muted, fontFamily:"'Inter',sans-serif", lineHeight:1.7, maxWidth:480, margin:"0 auto" }}>Some of the best friendships are made when you are both covered in spit-up and running on no sleep. These are great ways to find mom friends with kids the same age -- online and in your neighborhood.</div>
 </div>

 {[
 {
 name:"Meetup -- Mom Groups",
 desc:"Search for local mom groups, playdate meetups, and new parent groups in your city. Free to join and easy to find groups organized by your child's age.",
 url:"https://www.meetup.com/topics/moms",
 color:theme.accent,
 tag:"Local Meetups",
 },
 {
 name:"Peanut App",
 desc:"Think of it as a friend-finding app designed specifically for moms. Match with moms nearby who have kids the same age, share your interests, and meet for coffee.",
 url:"https://www.peanut-app.io",
 color:theme.purple,
 tag:"Mom Friend Finder",
 },
 {
 name:"MOPS International",
 desc:"Mothers of Preschoolers -- local groups for moms of babies through kindergarteners. Real meetups, food, friendship, and no judgment. Groups in thousands of cities.",
 url:"https://www.mops.org",
 color:theme.green,
 tag:"In-Person Groups",
 },
 {
 name:"Mommy & Me Classes",
 desc:"Search your local YMCA, community center, library, or recreation center for Mommy and Me classes -- yoga, music, art, swim. Great way to meet moms with same-age babies.",
 url:"https://www.ymca.net",
 color:theme.teal,
 tag:"Classes Near You",
 },
 {
 name:"Facebook Mom Groups",
 desc:"Search Facebook for mom groups in your city or neighborhood -- most areas have very active local groups for buy/sell/trade, playdates, restaurant recs, and real talk.",
 url:"https://www.facebook.com/groups",
 color:theme.blue,
 tag:"Online & Local",
 },
 {
 name:"Nextdoor",
 desc:"Your actual neighborhood app. Post in your local feed looking for park meetups, stroller walks, or families with kids the same age. Most neighborhoods have very active parent communities.",
 url:"https://www.nextdoor.com",
 color:theme.yellow,
 tag:"Your Neighborhood",
 },
 {
 name:"Library Story Times",
 desc:"Almost every public library in the US offers free weekly story times for babies, toddlers, and preschoolers. One of the easiest ways to meet local moms consistently.",
 url:"https://www.loc.gov/families",
 color:theme.orange,
 tag:"Free & Weekly",
 },
 {
 name:"Bumble BFF",
 desc:"Yes, the dating app has a friend-finding mode. A lot of moms use it specifically to find other mom friends. Same concept -- swipe, match, grab coffee.",
 url:"https://bumble.com/en/bff",
 color:theme.coral,
 tag:"Friend Finder App",
 },
 ].map((group,i)=>(
 <div key={i} style={{ ...c.card, borderLeft:`3px solid ${group.color}` }}>
 <div style={{ marginBottom:8 }}>
 <div style={{ fontSize:13, fontWeight:500, color:group.color, fontFamily:"'Inter',sans-serif", marginBottom:3 }}>{group.name}</div>
 <span style={{ fontSize:9, color:group.color, background:`${group.color}12`, border:`1px solid ${group.color}28`, borderRadius:3, padding:"2px 8px", fontFamily:"'Inter',sans-serif", letterSpacing:"0.06em", textTransform:"uppercase" }}>{group.tag}</span>
 </div>
 <p style={{ margin:"0 0 10px", fontSize:12, lineHeight:1.8, color:theme.muted, fontFamily:"'Inter',sans-serif" }}>{group.desc}</p>
 <a href={group.url} target="_blank" rel="noopener noreferrer"
 style={{ fontSize:10, color:group.color, letterSpacing:"0.06em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif", textDecoration:"none", borderBottom:`1px solid ${group.color}44`, paddingBottom:1 }}>
 Visit Website â†’
 </a>
 </div>
 ))}

 <div style={{ ...c.card, background:"#faf8f5", textAlign:"center" }}>
 <div style={{ fontSize:22, fontWeight:400, fontFamily:"'Cormorant Garamond',serif", fontStyle:"italic", marginBottom:8 }}>Motherhood is better together</div>
 <p style={{ margin:0, fontSize:13, color:theme.muted, lineHeight:1.9, fontFamily:"'Inter',sans-serif" }}>
 It might take a few tries to find your people -- and that is completely normal. Show up, be yourself, and give it time. Your village is out there.
 </p>
 </div>

 {/* Tips -- below the links */}
 <div style={{ marginTop:32, marginBottom:16, textAlign:"center" }}>
 <div style={{ fontWeight:400, fontFamily:"'Cormorant Garamond',serif", fontStyle:"italic", fontSize:32 }}>A Little Something for You</div>
 </div>
 <InfoBanner gradient="#faf8f5">You take care of everyone. These are here to take care of you.</InfoBanner>
 {momHealthTips.map((t,i) => (
 <div key={i} style={{ ...c.card, borderLeft:`3px solid ${theme.teal}` }}>
 <p style={{ margin:0, fontSize:13, lineHeight:1.9, color:theme.text, fontFamily:"'Inter',sans-serif", fontWeight:400 }}>{t.tip}</p>
 </div>
 ))}
 </>}
 </div>
 </>)}

 {/* FAMILY ACCESS */}
 {mainTab==="family" && (
 <div style={c.main}>

 {/* Header */}
 <div style={{ marginBottom:24 }}>
 <div style={{ fontSize:26, fontWeight:500 }}>Family Access</div>
 <div style={{ color:theme.muted, fontSize:14 }}>Share MamaOnTrack with your village -- caregivers, co-parents, grandparents, and more.</div>
 </div>

 {/* Coming Soon Banner */}
 <div style={{ ...c.card, background:"linear-gradient(135deg,#ffe0ec,#f5eeff)", border:"none", marginBottom:20 }}>
 <div style={{ display:"flex", alignItems:"center", gap:12, marginBottom:12 }}>
 <span style={{ fontSize:32 }}></span>
 <div>
 <div style={{ fontWeight:500, fontSize:16, color:theme.accent }}>Coming in Version 2.0</div>
 <div style={{ fontSize:13, color:theme.muted }}>Shared access is currently in development. Here's a preview of what's coming.</div>
 </div>
 </div>
 </div>

 {/* How it works */}
 <div style={c.card}>
 <div style={c.sTitle}>How Family Access Works</div>
 {[
              { step:"1", icon:"", title:"You create your family group", desc:"As the account owner, you set up your MamaOnTrack family. All your children and data are already there." },
              { step:"2", icon:"", title:"Invite caregivers by email or link", desc:"Send a secure invite link to your partner, nanny, grandparent, or co-parent. They create their own login." },
              { step:"3", icon:"", title:"You choose their access level", desc:"Assign each caregiver a role -- Admin, Co-Parent, Caregiver, or View Only. You stay in control." },
              { step:"4", icon:"", title:"Everything syncs in real time", desc:"When dad logs a bottle at 3am, your app updates instantly. No more guessing if baby was fed." },
 ].map((item,i)=>(
 <div key={i} style={{ display:"flex", gap:14, padding:"14px 0", borderBottom: i<3 ? `1px solid ${theme.border}` : "none" }}>
 <div style={{ width:32, height:32, borderRadius:"50%", background:`linear-gradient(135deg,${theme.accent},${theme.purple})`, flexShrink:0, display:"flex", alignItems:"center", justifyContent:"center", color:"#fff", fontWeight:500, fontSize:14 }}>{item.step}</div>
 <div>
 <div style={{ fontWeight:500, fontSize:14 }}>{item.icon} {item.title}</div>
 <div style={{ fontSize:13, color:theme.muted, marginTop:3, lineHeight:1.6 }}>{item.desc}</div>
 </div>
 </div>
 ))}
 </div>

 {/* Access levels */}
 <div style={c.card}>
 <div style={c.sTitle}>Caregiver Access Levels</div>
 {[
 { role:" Admin (You)", color:theme.accent, view:true, log:true, edit:true, del:true, invite:true, desc:"Full access to everything. Only you can invite/remove members." },
 { role:" Co-Parent", color:theme.purple, view:true, log:true, edit:true, del:true, invite:false, desc:"Full logging and editing access. Cannot manage family members." },
 { role:" Caregiver", color:theme.blue, view:true, log:true, edit:false, del:false, invite:false, desc:"Can log feedings, diapers, and symptoms. Cannot edit or delete." },
 { role:" View Only", color:theme.green, view:true, log:false, edit:false, del:false, invite:false, desc:"Can see all data but cannot add or change anything." },
 ].map((r,i)=>(
 <div key={i} style={{ marginBottom:14, padding:14, background:`${r.color}0d`, border:`1px solid ${r.color}33`, borderRadius:6 }}>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:8, flexWrap:"wrap", gap:6 }}>
 <div style={{ fontWeight:500, fontSize:14, color:r.color }}>{r.role}</div>
 <div style={{ display:"flex", gap:6, flexWrap:"wrap" }}>
 {[["View",r.view],["Log",r.log],["Edit",r.edit],["Delete",r.del],["Invite",r.invite]].map(([label,allowed])=>(
 <span key={label} style={{ fontSize:11, padding:"3px 10px", borderRadius:999, background: allowed ? `${theme.green}20` : `${theme.muted}15`, color: allowed ? theme.green : theme.muted, border:`1px solid ${allowed?theme.green:theme.border}`, fontWeight:500 }}>
 {allowed ? "" : ""} {label}
 </span>
 ))}
 </div>
 </div>
 <div style={{ fontSize:12, color:theme.muted, lineHeight:1.6 }}>{r.desc}</div>
 </div>
 ))}
 </div>

 {/* Mock invite UI */}
 <div style={c.card}>
 <div style={c.sTitle}>Current Family Members -- Preview</div>
 {[
 { name:"You (Admin)", email:"mama@email.com", role:" Admin", color:theme.accent, status:"Active", avatar:"" },
 { name:"Alex (Partner)", email:"alex@email.com", role:" Co-Parent", color:theme.purple, status:"Active", avatar:"" },
 { name:"Grandma Rose", email:"rose@email.com", role:" View Only", color:theme.green, status:"Active", avatar:"" },
 { name:"Nanny Invite", email:"nanny@email.com", role:" Caregiver", color:theme.blue, status:"Pending", avatar:"" },
 ].map((m,i)=>(
 <div key={i} style={{ display:"flex", alignItems:"center", gap:12, padding:"12px 0", borderBottom: i<3 ? `1px solid ${theme.border}` : "none" }}>
 <div style={{ width:40, height:40, borderRadius:"50%", background:`${m.color}20`, border:`2px solid ${m.color}44`, display:"flex", alignItems:"center", justifyContent:"center", fontSize:20, flexShrink:0 }}>{m.avatar}</div>
 <div style={{ flex:1 }}>
 <div style={{ fontWeight:400, fontSize:18, fontFamily:"'Cormorant Garamond',serif", fontStyle:"italic" }}>{m.name}</div>
 <div style={{ fontSize:12, color:theme.muted }}>{m.email}</div>
 </div>
 <div style={{ display:"flex", flexDirection:"column", alignItems:"flex-end", gap:4 }}>
 <span style={c.badge(m.color)}>{m.role}</span>
 <span style={{ ...c.badge(m.status==="Active"?theme.green:theme.yellow), fontSize:10 }}>{m.status}</span>
 </div>
 </div>
 ))}
 {/* Mock invite button */}
 <button style={{ ...c.btn(), width:"100%", marginTop:16, opacity:0.6, cursor:"not-allowed" }}>
 + Invite a Caregiver (Available in v2.0)
 </button>
 </div>

 {/* What syncs */}
 <div style={c.card}>
 <div style={c.sTitle}>What Syncs Across All Caregivers</div>
 <div style={{ display:"flex", flexWrap:"wrap", gap:8 }}>
 {[" Feeding logs"," Diaper logs"," Sleep tracking","Medications"," Symptoms"," Family calendar"," Vaccine records"," Growth data"," Allergy alerts"," Doctor visits"," Vitals & labs"," Milestones"].map((item,i)=>(
 <span key={i} style={{ ...c.badge(theme.green), fontSize:12, padding:"6px 12px" }}>{item}</span>
 ))}
 </div>
 </div>

 {/* Tech note for developers */}
 <div style={{ ...c.card, background:"linear-gradient(135deg,#e8f4ff,#f0e8ff)", border:"none" }}>
 <div style={{ fontWeight:500, fontSize:14, marginBottom:8, color:theme.blue }}>For Developers -- Technical Requirements</div>
 <div style={{ display:"flex", flexDirection:"column", gap:8 }}>
 {[
 { icon:"", t:"Cloud database", d:"Firebase Firestore or Supabase -- real-time listeners for instant sync across devices" },
 { icon:"", t:"Authentication", d:"Firebase Auth or Supabase Auth -- email/password + Google/Apple Sign-In" },
 { icon:"", t:"Family data model", d:"Family group ID scopes all data -- each user belongs to one or more families" },
 { icon:"", t:"Real-time sync", d:"Firestore onSnapshot listeners push updates to all active sessions instantly" },
 { icon:"", t:"Invite system", d:"Email invites with secure tokenized links -- invitee creates account and joins family" },
 { icon:"", t:"Role-based access", d:"Firestore security rules enforce read/write permissions per role at the database level" },
 ].map((item,i)=>(
 <div key={i} style={{ display:"flex", gap:10, padding:"8px 0", borderBottom: i<5?`1px solid ${theme.border}`:"none" }}>
 <span style={{ fontSize:18, flexShrink:0 }}>{item.icon}</span>
 <div><div style={{ fontWeight:500, fontSize:13 }}>{item.t}</div><div style={{ fontSize:12, color:theme.muted, lineHeight:1.5, marginTop:2 }}>{item.d}</div></div>
 </div>
 ))}
 </div>
 </div>

 {/* Ad-Free Promise */}
 <div style={{ ...c.card, background:"linear-gradient(135deg,#f3f7f5,#f0f5f7)", border:`1px solid ${theme.green}44`, marginBottom:16 }}>
 <div style={{ display:"flex", alignItems:"center", gap:12, marginBottom:10 }}>
 <span style={{ fontSize:32 }}></span>
 <div>
 <div style={{ fontWeight:500, fontSize:16, color:theme.green }}>Always Ad-Free. No Exceptions.</div>
 <div style={{ fontSize:12, color:theme.muted, marginTop:2 }}>MamaOnTrack will never show advertisements -- on any plan, at any price.</div>
 </div>
 </div>
 <p style={{ margin:"0 0 12px", fontSize:13, lineHeight:1.8, color:theme.text }}>
 You are paying for a health tool to care for your family -- not to be marketed to. Your data will never be sold, shared with advertisers, or used for ad targeting. Ever.
 </p>
 <div style={{ display:"flex", flexWrap:"wrap", gap:8 }}>
 {[
 " Zero ads on all plans", " No data sold to advertisers",
 " No sponsored content", " No tracking pixels",
 " No pop-ups or banners", " Revenue from users only",
 ].map((b,i)=>(
 <span key={i} style={{ fontSize:12, padding:"5px 12px", borderRadius:999, background:`${theme.green}18`, color:theme.green, border:`1px solid ${theme.green}44`, fontWeight:500 }}>{b}</span>
 ))}
 </div>
 </div>

 {/* Freemium Model */}
 <div style={{ ...c.card, background:"linear-gradient(135deg,#faf8f5,#f5f0ea)", border:"none" }}>
 <div style={{ fontWeight:500, fontSize:16, marginBottom:4 }}>Pricing Model -- Free to Download</div>
 <div style={{ fontSize:13, color:theme.muted, marginBottom:20, lineHeight:1.7 }}>
 MamaOnTrack is free to download with core features available to everyone. Unlock the full experience with a one-time purchase or choose a monthly plan -- whichever works best for your family.
 </div>

 {/* Plan cards */}
 <div style={{ display:"flex", flexDirection:"column", gap:12, marginBottom:20 }}>

 {/* Free */}
 <div style={{ padding:16, background:"#fff", border:`1px solid ${theme.border}`, borderRadius:6 }}>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:8 }}>
 <div style={{ fontWeight:500, fontSize:16 }}> Free</div>
 <div style={{ fontSize:22, fontWeight:500, color:theme.green }}>$0</div>
 </div>
 <div style={{ fontSize:12, color:theme.muted, marginBottom:10 }}>Free forever. No credit card needed.</div>
 <div style={{ display:"flex", flexDirection:"column", gap:4 }}>
 {[
 " 1 child profile",
 " Symptom, med & visit logging",
 " Vaccine schedule (AAP 2026)",
 " CDC milestone checklist",
 " Feeding & diaper log",
 " Postpartum checklist",
 " Nurse tips",
 " AI Sleep Planner",
 " Shared family access",
 " Multiple children",
 " Data export",
 " Medication reminders",
 ].map((f,i)=>(
 <div key={i} style={{ fontSize:13, color: f.startsWith("") ? theme.muted : theme.text, display:"flex", gap:8 }}>
 <span style={{ color: f.startsWith("") ? theme.green : theme.muted, fontWeight:500, flexShrink:0 }}>{f.slice(0,1)}</span>
 <span>{f.slice(2)}</span>
 </div>
 ))}
 </div>
 </div>

 {/* Premium -- Monthly */}
 <div style={{ padding:16, background:"linear-gradient(135deg,#faf8f5,#f5f0ea)", border:`2px solid ${theme.accent}`, borderRadius:6, position:"relative" }}>
 <div style={{ position:"absolute", top:-12, left:"50%", transform:"translateX(-50%)", background:`linear-gradient(135deg,${theme.accent},${theme.purple})`, color:"#fff", fontSize:11, fontWeight:500, padding:"4px 16px", borderRadius:999, whiteSpace:"nowrap" }}>
 MOST POPULAR
 </div>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:4 }}>
 <div style={{ fontWeight:500, fontSize:16, color:theme.accent }}> Premium Monthly</div>
 <div>
 <div style={{ fontSize:22, fontWeight:500, color:theme.accent }}>$6.99<span style={{ fontSize:13, fontWeight:500, color:theme.muted }}>/mo</span></div>
 </div>
 </div>
 <div style={{ fontSize:12, color:theme.muted, marginBottom:10 }}>Cancel anytime. Billed monthly.</div>
 <div style={{ display:"flex", flexDirection:"column", gap:4 }}>
 {[
 " Everything in Free",
 " Unlimited children",
 " Shared family access (up to 5)",
 " AI Sleep Planner",
 " Medication & appointment reminders",
 " Vitals & lab tracking",
 " Allergy action plans",
 " Data export (PDF)",
 " Priority support",
 " Ad-free always",
 ].map((f,i)=>(
 <div key={i} style={{ fontSize:13, color:theme.text, display:"flex", gap:8 }}>
 <span style={{ color:theme.accent, fontWeight:500, flexShrink:0 }}></span>
 <span>{f.slice(2)}</span>
 </div>
 ))}
 </div>
 </div>

 {/* Lifetime */}
 <div style={{ padding:16, background:"linear-gradient(135deg,#faf8f5,#f5f0ea)", border:`2px solid ${theme.yellow}`, borderRadius:6, position:"relative" }}>
 <div style={{ position:"absolute", top:-12, left:"50%", transform:"translateX(-50%)", background:`linear-gradient(135deg,${theme.yellow},${theme.orange})`, color:"#fff", fontSize:11, fontWeight:500, padding:"4px 16px", borderRadius:999, whiteSpace:"nowrap" }}>
 BEST VALUE
 </div>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"flex-start", marginBottom:4 }}>
 <div style={{ fontWeight:500, fontSize:16, color:theme.yellow }}> Lifetime Access</div>
 <div style={{ textAlign:"right" }}>
 <div style={{ fontSize:22, fontWeight:500, color:theme.yellow }}>$49.99</div>
 <div style={{ fontSize:11, color:theme.muted }}>one-time . pay once, own forever</div>
 </div>
 </div>
 <div style={{ fontSize:12, color:theme.muted, marginBottom:10 }}>
 No recurring fees. No renewals. Yours forever -- including all future updates.
 </div>
 <div style={{ display:"flex", flexDirection:"column", gap:4 }}>
 {[
 " Everything in Premium Monthly",
 " Unlimited family members",
 " All future feature updates included",
 " No monthly billing ever",
 " Ad-free always",
 ].map((f,i)=>(
 <div key={i} style={{ fontSize:13, color:theme.text, display:"flex", gap:8 }}>
 <span style={{ color:theme.yellow, fontWeight:500, flexShrink:0 }}></span>
 <span>{f.slice(2)}</span>
 </div>
 ))}
 </div>
 <div style={{ marginTop:12, padding:"8px 12px", background:`${theme.yellow}18`, borderRadius:6, fontSize:12, color:theme.text }}>
 Break-even vs monthly: just 8 months. After that it's pure savings.
 </div>
 </div>

 </div>

 {/* Feature comparison table */}
 <div style={{ fontWeight:500, fontSize:14, marginBottom:12 }}> Full Feature Comparison</div>
 <div style={{ border:`1px solid ${theme.border}`, borderRadius:6, overflow:"hidden" }}>
 {/* Header */}
 <div style={{ display:"grid", gridTemplateColumns:"2fr 1fr 1fr 1fr", background:`${theme.accent}15`, padding:"10px 14px", borderBottom:`1px solid ${theme.border}` }}>
 {["Feature","Free","Monthly","Lifetime"].map((h,i)=>(
 <div key={i} style={{ fontWeight:500, fontSize:12, color: i===0?theme.muted:i===1?theme.green:i===2?theme.accent:theme.yellow, textAlign: i>0?"center":"left" }}>{h}</div>
 ))}
 </div>
 {[
 ["Symptom & med logging", "","",""],
 ["Vaccine schedule (AAP 2026)", "","",""],
 ["CDC milestone checklist", "","",""],
 ["Feeding & diaper log", "","",""],
 ["Postpartum care & PPD resources", "","",""],
 ["Nurse tips", "","",""],
 ["Number of children", "1","Unlimited","Unlimited"],
 ["Shared family access", "","Up to 5","Unlimited"],
 ["AI Sleep Planner", "","",""],
 ["Medication reminders", "","",""],
 ["Vitals & labs", "","",""],
 ["Allergy action plans", "","",""],
 ["Data export (PDF)", "","",""],
 ["Future updates", "",""," Always"],
 ["Ads", "None","None","None"],
 ].map((row, i)=>(
 <div key={i} style={{ display:"grid", gridTemplateColumns:"2fr 1fr 1fr 1fr", padding:"9px 14px", borderBottom: i<14?`1px solid ${theme.border}`:"none", background: i%2===0?"#fff":"#ffffff" }}>
 <div style={{ fontSize:13, color:theme.text }}>{row[0]}</div>
 {[row[1],row[2],row[3]].map((v,j)=>(
 <div key={j} style={{ textAlign:"center", fontSize:13, fontWeight: v===""||v==="None"?700:500, color: v===""?theme.green: v===""?theme.muted: v==="None"?theme.green: j===1?theme.accent:theme.yellow }}>
 {v}
 </div>
 ))}
 </div>
 ))}
 </div>
 </div>

 </div>
 )}
 {modal?.isEvent ? (
 <div style={c.overlay} onClick={()=>setModal(null)}>
 <div style={c.modalBox} onClick={e=>e.stopPropagation()}>
 <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:20 }}>
 <h3 style={{ margin:0, fontSize:18, fontWeight:500 }}>{modal.editing?" Edit Event":" Add Event"}</h3>
 <button onClick={()=>setModal(null)} style={{ background:"none", border:"none", color:theme.muted, cursor:"pointer", fontSize:20 }}></button>
 </div>
 {modal.fields.map(f=><FormField key={f.field} {...f} form={form} setForm={setForm} />)}
 <div style={{ display:"flex", gap:10, marginTop:20 }}>
 <button style={c.btn()} onClick={saveEvent}>{modal.editing?"Save Changes":"Add Event"}</button>
 <button style={c.ghostBtn} onClick={()=>setModal(null)}>Cancel</button>
 </div>
 </div>
 </div>
 ) : <EntryModal modal={modal} form={form} setForm={setForm} setModal={setModal} saveEntry={saveEntry} />}

 <DeleteModal confirmDelete={confirmDelete} setConfirmDelete={setConfirmDelete} deleteEntry={deleteEntry} />
 <EventDetailPanel />

 {showAddKid && (
 <div style={c.overlay} onClick={()=>setShowAddKid(false)}>
 <div style={c.modalBox} onClick={e=>e.stopPropagation()}>
 <h3 style={{ margin:"0 0 20px", fontWeight:500 }}>Add a Child</h3>
 {[["Name","name","text"],["Date of Birth","dob","date"],["Avatar Emoji","avatar","text"]].map(([label,field,type])=>(
 <div key={field} style={{ marginBottom:14 }}>
 <label style={c.label}>{label}</label>
 <input style={c.input} type={type} value={newKid[field]} onChange={e=>{ const v=e.target.value; setNewKid(prev=>({...prev,[field]:v})); }} />
 </div>
 ))}
 <div style={{ marginBottom:14 }}>
 <label style={c.label}>Blood Type</label>
 <select style={c.input} value={newKid.bloodType} onChange={e=>{ const v=e.target.value; setNewKid(prev=>({...prev,bloodType:v})); }}>
 {["A+","A-","B+","B-","AB+","AB-","O+","O-"].map(t=><option key={t}>{t}</option>)}
 </select>
 </div>
 <div style={{ display:"flex", gap:10 }}>
 <button style={c.btn()} onClick={addKid}>Add Child</button>
 <button style={c.ghostBtn} onClick={()=>setShowAddKid(false)}>Cancel</button>
 </div>
 </div>
 </div>
 )}

 {/* â•â•â•â•â•â• PRIVACY â•â•â•â•â•â• */}
 {mainTab==="privacy" && (
 <div style={c.main}>
 <div style={{ marginBottom:24 }}>
 <div style={{ fontSize:44, fontWeight:400, fontFamily:"'Cormorant Garamond',serif", fontStyle:"italic" }}>Privacy & Security</div>
 <div style={{ fontSize:12, color:theme.muted, marginTop:4, fontFamily:"'Inter',sans-serif" }}>Your family's health data is yours. Always.</div>
 </div>

 {/* Core promise */}
 <div style={{ ...c.card, borderLeft:`3px solid ${theme.accent}`, background:"#faf8f5" }}>
 <div style={c.sTitle}>Our Privacy Promise</div>
 <p style={{ margin:0, fontSize:13, lineHeight:1.9, color:theme.text, fontFamily:"'Inter',sans-serif" }}>
 MamaOnTrack was built by a nurse and a mother. We understand that the information you store here -- your child's health history, your postpartum journey, your family's medical records -- is among the most personal data that exists. We treat it that way.
 </p>
 <div style={{ display:"flex", flexWrap:"wrap", gap:8, marginTop:16 }}>
 {["Your data is never sold","No advertising -- ever","No third-party trackers","Encrypted in transit and at rest","You own your data","Delete your account anytime"].map((item,i)=>(
 <div key={i} style={{ display:"flex", alignItems:"center", gap:8, padding:"6px 14px", borderRadius:3, background:`${theme.green}10`, border:`1px solid ${theme.green}28` }}>
 <div style={{ width:6, height:6, borderRadius:"50%", background:theme.green, flexShrink:0 }} />
 <span style={{ fontSize:11, color:theme.green, fontFamily:"'Inter',sans-serif", letterSpacing:"0.03em" }}>{item}</span>
 </div>
 ))}
 </div>
 </div>

 {/* What we collect */}
 <div style={c.card}>
 <div style={c.sTitle}>What Data We Collect</div>
 {[
 { title:"Health records you enter", desc:"Symptoms, medications, vaccines, growth data, vitals, and all other entries you log. This data is stored securely and is only accessible by you and caregivers you explicitly invite." },
 { title:"Account information", desc:"Your name, email address, and password (stored as an encrypted hash -- we never see your password). Used only for authentication." },
 { title:"Children's information", desc:"Names, dates of birth, and health data for each child you add. Scoped to your family account only." },
 { title:"Usage data", desc:"Anonymous, aggregated data about how features are used -- never tied to your identity. Used only to improve the app." },
 ].map((item,i)=>(
 <div key={i} style={{ padding:"12px 0", borderBottom:i<3?`1px solid ${theme.border}`:"none" }}>
 <div style={{ fontWeight:500, fontSize:12, letterSpacing:"0.03em", fontFamily:"'Inter',sans-serif", marginBottom:4 }}>{item.title}</div>
 <div style={{ fontSize:12, color:theme.muted, lineHeight:1.7, fontFamily:"'Inter',sans-serif" }}>{item.desc}</div>
 </div>
 ))}
 </div>

 {/* What we never do */}
 <div style={c.card}>
 <div style={c.sTitle}>What We Will Never Do</div>
 {[
 { title:"Sell your data", desc:"Your health data, your children's records, and your personal information will never be sold to any third party -- not advertisers, not data brokers, not anyone." },
 { title:"Show you advertisements", desc:"MamaOnTrack is 100% ad-free on every plan. We do not use ad networks, ad SDKs, or behavioral targeting of any kind." },
 { title:"Share with insurers or employers", desc:"Your health information is never shared with insurance companies, employers, or government entities without your explicit written consent or a legal requirement." },
 { title:"Use your data to train AI models", desc:"Your personal entries and health records are never used to train artificial intelligence models." },
 { title:"Access your data without permission", desc:"Our team does not access individual user records except when explicitly required to resolve a support issue you have reported, with your consent." },
 ].map((item,i)=>(
 <div key={i} style={{ display:"flex", gap:12, padding:"12px 0", borderBottom:i<4?`1px solid ${theme.border}`:"none" }}>
 <div style={{ width:20, height:20, borderRadius:3, background:`${theme.coral}12`, border:`1px solid ${theme.coral}33`, display:"flex", alignItems:"center", justifyContent:"center", flexShrink:0, marginTop:1 }}>
 <span style={{ fontSize:10, color:theme.coral, fontWeight:500 }}>âœ•</span>
 </div>
 <div>
 <div style={{ fontWeight:500, fontSize:12, fontFamily:"'Inter',sans-serif", marginBottom:4 }}>{item.title}</div>
 <div style={{ fontSize:12, color:theme.muted, lineHeight:1.7, fontFamily:"'Inter',sans-serif" }}>{item.desc}</div>
 </div>
 </div>
 ))}
 </div>

 {/* How we protect */}
 <div style={c.card}>
 <div style={c.sTitle}>How We Protect Your Data</div>
 {[
 { title:"Encryption in transit", desc:"All data sent between your device and our servers is encrypted using TLS -- the same technology used by banks." },
 { title:"Encryption at rest", desc:"All data stored in our database is encrypted at rest. Even in the unlikely event of a breach, your data remains protected." },
 { title:"Secure authentication", desc:"Passwords are never stored in plain text. We use industry-standard hashing. You can also sign in with Apple or Google for additional security." },
 { title:"Role-based access", desc:"Family access permissions are enforced at the database level. A Caregiver cannot access data outside their assigned role even if they try to bypass the app." },
 { title:"Minimal data collection", desc:"We only collect what is necessary for the app to function. We do not collect location data, contacts, camera roll, or microphone access beyond what you explicitly use." },
 ].map((item,i)=>(
 <div key={i} style={{ display:"flex", gap:12, padding:"12px 0", borderBottom:i<4?`1px solid ${theme.border}`:"none" }}>
 <div style={{ width:20, height:20, borderRadius:3, background:`${theme.green}12`, border:`1px solid ${theme.green}33`, display:"flex", alignItems:"center", justifyContent:"center", flexShrink:0, marginTop:1 }}>
 <span style={{ fontSize:10, color:theme.green, fontWeight:500 }}>âœ“</span>
 </div>
 <div>
 <div style={{ fontWeight:500, fontSize:12, fontFamily:"'Inter',sans-serif", marginBottom:4 }}>{item.title}</div>
 <div style={{ fontSize:12, color:theme.muted, lineHeight:1.7, fontFamily:"'Inter',sans-serif" }}>{item.desc}</div>
 </div>
 </div>
 ))}
 </div>

 {/* Your rights */}
 <div style={c.card}>
 <div style={c.sTitle}>Your Rights</div>
 {[
 { title:"Access your data", desc:"You can export a full copy of all your health records at any time from within the app (Premium) or by contacting us." },
 { title:"Delete your account", desc:"You can permanently delete your account and all associated data at any time. Deletion is immediate and irreversible." },
 { title:"Correct your information", desc:"You can edit or delete any entry in the app at any time." },
 { title:"Withdraw consent", desc:"You can revoke any caregiver's access at any time from the Family Access tab." },
 { title:"Contact us", desc:"For any privacy questions or concerns, contact us at privacy@mamaontrack.com. We respond within 48 hours." },
 ].map((item,i)=>(
 <div key={i} style={{ padding:"12px 0", borderBottom:i<4?`1px solid ${theme.border}`:"none" }}>
 <div style={{ fontWeight:500, fontSize:12, fontFamily:"'Inter',sans-serif", marginBottom:4 }}>{item.title}</div>
 <div style={{ fontSize:12, color:theme.muted, lineHeight:1.7, fontFamily:"'Inter',sans-serif" }}>{item.desc}</div>
 </div>
 ))}
 </div>

 {/* AI note */}
 <div style={{ ...c.card, background:"#faf8f5", borderLeft:`3px solid ${theme.purple}` }}>
 <div style={c.sTitle}>A Note About AI Features</div>
 <p style={{ margin:0, fontSize:13, lineHeight:1.9, color:theme.text, fontFamily:"'Inter',sans-serif" }}>
 The AI Sleep Planner and Visit Scanner use the Anthropic Claude API. When you use these features, anonymized data is sent securely to Anthropic's API to generate your results. This data is not stored by Anthropic beyond the immediate request and is never used to train AI models. We never send identifiable personal health information to any AI service without your explicit consent.
 </p>
 </div>

 {/* Legal links */}
 <div style={{ ...c.card, textAlign:"center" }}>
 <div style={{ fontSize:12, color:theme.muted, lineHeight:1.9, fontFamily:"'Inter',sans-serif", marginBottom:12 }}>Privacy Policy and Terms of Service will be linked here at launch</div>
 <div style={{ display:"flex", justifyContent:"center", gap:24, flexWrap:"wrap" }}>
 {["Privacy Policy","Terms of Service","HIPAA Notice","Contact Us"].map((link,i)=>(
 <div key={i} style={{ fontSize:11, color:theme.accent, letterSpacing:"0.04em", fontFamily:"'Inter',sans-serif", cursor:"pointer", borderBottom:`1px solid ${theme.accent}44`, paddingBottom:1 }}>{link}</div>
 ))}
 </div>
 </div>

 </div>
 )}

 {/* Disclosure Footer */}
 <div style={{ borderTop:"1px solid #e8e2db", padding:"24px 24px 32px", background:"#faf8f5", marginTop:8 }}>
 <p style={{ margin:"0 0 10px", fontSize:10, color:"#8a8480", lineHeight:1.9, textAlign:"center", letterSpacing:"0.02em", fontFamily:"'Inter',sans-serif", maxWidth:600, marginLeft:"auto", marginRight:"auto" }}>
 The information provided in MamaOnTrack is for general tracking and educational purposes only. Content is informed by pediatric and medical professionals and current evidence-based guidelines, including the American Academy of Pediatrics (AAP) and the Centers for Disease Control and Prevention (CDC). MamaOnTrack is not a substitute for professional medical advice, diagnosis, or treatment. Always consult your healthcare provider, pediatrician, or qualified medical professional with any questions or concerns regarding your health or your child&#39;s health. If you are experiencing a medical emergency, call 911 immediately.
 </p>
 <div style={{ width:32, height:1, background:"#e8e2db", margin:"0 auto 10px" }} />
 <p style={{ margin:0, fontSize:10, color:"#b5b0ab", textAlign:"center", letterSpacing:"0.1em", textTransform:"uppercase", fontFamily:"'Inter',sans-serif" }}>
 MamaOnTrack &#183; Built by a nurse mom, for every mom
 </p>
 </div>
 </div>
 );
}
