
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#176b45">
<title>Fayyaa Fi Nyaata by Abayworld</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f2f7f3;color:#24352b;line-height:1.6}
header{background:#176b45;color:white;text-align:center;padding:25px 12px}
header h1{margin:0;font-size:27px}
header p{margin:5px}
select,button{padding:11px;border:0;border-radius:8px;background:#176b45;color:white;margin:3px;cursor:pointer}
header select{background:white;color:#176b45}
nav{background:white;padding:10px;display:flex;justify-content:center;flex-wrap:wrap;position:sticky;top:0;z-index:2}
main{max-width:850px;margin:auto;padding:14px}
.card{background:white;padding:18px;margin:14px 0;border-radius:13px;box-shadow:0 2px 9px #0001}
h2{color:#176b45}
.food{background:#eaf5ed;padding:12px;margin:10px 0;border-radius:9px}
footer{background:#176b45;color:white;text-align:center;padding:20px}
a{color:#176b45}
.hidden{display:none}
</style>
</head>
<body>

<header>
<h1>🌿 Fayyaa Fi Nyaata</h1>
<p>by Abayworld</p>
<p>Healthy Food • Healthy Life</p>
<select id="lang" onchange="languageChange()">
<option value="en">English</option>
<option value="om">Afaan Oromo</option>
<option value="am">አማርኛ</option>
</select>
</header>

<nav>
<button onclick="show('home')">Home</button>
<button onclick="show('nutrition')">Nutrition</button>
<button onclick="show('diabetes')">Diabetes</button>
<button onclick="show('disease')">Diseases</button>
<button onclick="show('lab')">Laboratory</button>
<button onclick="show('about')">About</button>
</nav>

<main>
<section id="home" class="card">
<h2 id="welcome">Welcome to Fayyaa Fi Nyaata!</h2>
<p id="intro">Your guide to healthy eating and disease prevention.</p>
<h3>Our mission</h3>
<p>To improve community health through accessible nutrition and health education.</p>
<div class="food">🥗 Healthy nutrition</div>
<div class="food">🩺 Disease prevention</div>
<div class="food">🌿 Healthy lifestyle</div>
</section>

<section id="nutrition" class="card hidden">
<h2>🥗 Ethiopian Food and Nutrition</h2>
<div class="food">
<h3>Teff and Injera</h3>
<p>Teff is a nutritious whole grain containing fiber, protein and minerals. Choose suitable injera portions and balance your meal with vegetables and protein.</p>
</div>
<div class="food">
<h3>Kuduraa - Vegetables</h3>
<p>Cabbage, spinach, carrots, tomatoes, broccoli and other seasonal vegetables provide vitamins and fiber.</p>
</div>
<div class="food">
<h3>Muduraa - Fruits</h3>
<p>Enjoy fresh oranges, papaya, bananas, avocado and other fruits in appropriate portions.</p>
</div>
<div class="food">
<h3>Protein</h3>
<p>Beans, lentils, peas, eggs, fish and lean meat support body growth and repair.</p>
</div>
<div class="food">
<h3>Water</h3>
<p>Drink safe water regularly to maintain hydration.</p>
</div>
</section>

<section id="diabetes" class="card hidden">
<h2>🩺 Diabetes-Friendly Ethiopian Diet</h2>
<p>Diabetes is a condition characterized by high blood glucose. Healthy eating and appropriate medical care help manage it.</p>
<h3>Balanced plate method</h3>
<div class="food">
<b>½ plate:</b> Non-starchy vegetables such as cabbage, spinach and broccoli.
</div>
<div class="food">
<b>¼ plate:</b> Protein such as beans, fish, eggs or lean meat.
</div>
<div class="food">
<b>¼ plate:</b> Carbohydrates such as injera, teff or other grains.
</div>
<h3>Understanding injera</h3>
<ul>
<li>Teff injera can be part of a diabetes-friendly diet.</li>
<li>Injera still contains carbohydrates and affects blood glucose.</li>
<li>Pay attention to portion size.</li>
<li>Combine injera with vegetables and protein.</li>
<li>Monitor blood glucose as advised by your healthcare professional.</li>
</ul>
<h3>Sample Ethiopian daily meal plan</h3>
<div class="food"><b>Breakfast:</b> Boiled egg, a suitable portion of whole-grain bread and vegetables.</div>
<div class="food"><b>Lunch:</b> Teff injera, vegetable wot and lentils.</div>
<div class="food"><b>Snack:</b> A small portion of fresh fruit.</div>
<div class="food"><b>Dinner:</b> Vegetables, beans and a suitable portion of injera.</div>
<p><b>Important:</b> This is an educational example, not an individualized prescription. Meal portions should account for medication, glucose readings, activity and personal nutritional needs. Do not stop prescribed medication.</p>
</section>

<section id="disease" class="card hidden">
<h2>❤️ Disease Prevention</h2>
<div class="food">
<h3>Hypertension</h3>
<p>Limit excess salt, eat vegetables, exercise regularly and monitor blood pressure.</p>
</div>
<div class="food">
<h3>Obesity</h3>
<p>Balanced meals, regular physical activity and healthy lifestyle habits can help maintain a healthy weight.</p>
</div>
<div class="food">
<h3>Malnutrition</h3>
<p>Eat a diverse diet containing energy, protein, vitamins and minerals. Seek medical assessment when needed.</p>
</div>
</section>

<section id="lab" class="card hidden">
<h2>🔬 Medical Laboratory Education</h2>
<p>Learn about common laboratory investigations and their importance.</p>
<div class="food"><b>Blood glucose:</b> Helps assess blood sugar levels.</div>
<div class="food"><b>Complete Blood Count (CBC):</b> Measures different blood cell components.</div>
<div class="food"><b>Lipid profile:</b> Measures blood cholesterol and triglycerides.</div>
<div class="food"><b>Urinalysis:</b> Examines urine characteristics and components.</div>
<p>Laboratory results should be interpreted alongside clinical findings by qualified healthcare professionals.</p>
</section>

<section id="about" class="card hidden">
<h2>About Abayworld</h2>
<p>Created by Abayneh Tenkolu.</p>
<p>Medical Laboratory Professional.</p>
<p>Our mission is to make nutrition and health education accessible in Afaan Oromo, Amharic and English.</p>
<h3>Follow our YouTube channel</h3>
<a href="https://youtube.com/@abayyetlij" target="_blank">Subscribe to Abayworld YouTube</a>
</section>
</main>

<footer>
<p>© 2027 Fayyaa Fi Nyaata by Abayworld</p>
<p>Healthy Food • Healthy Life 🌿</p>
<p>General educational information, not a substitute for medical care.</p>
</footer>

<script>
const translations={
en:{
welcome:"Welcome to Fayyaa Fi Nyaata!",
intro:"Your guide to healthy eating and disease prevention."
},
om:{
welcome:"Baga gara Fayyaa Fi Nyaata dhuftan!",
intro:"Qajeelfama nyaata fayya qabeessaa fi ittisa dhukkubaa."
},
am:{
welcome:"ወደ ጤና እና ምግብ በደህና መጡ!",
intro:"ስለ ጤናማ አመጋገብ እና በሽታ መከላከል ይማሩ።"
}
};
function languageChange(){
let l=document.getElementById('lang').value;
document.getElementById('welcome').textContent=translations[l].welcome;
document.getElementById('intro').textContent=translations[l].intro;
}
function show(id){
document.querySelectorAll('main section').forEach(s=>s.classList.add('hidden'));
document.getElementById(id).classList.remove('hidden');
window.scrollTo(0,0);
}
</script>
</body>
</html>

<style>
#ethiopian-diabetes-guide {
  font-family: Arial, sans-serif;
  line-height: 1.7;
  color: #24352b;
  max-width: 950px;
  margin: 20px auto;
  padding: 15px;
}
#ethiopian-diabetes-guide h2 {
  color: #176b45;
  text-align: center;
}
#ethiopian-diabetes-guide .guide-intro {
  background: #eaf5ed;
  padding: 16px;
  border-radius: 12px;
  margin-bottom: 20px;
}
#ethiopian-diabetes-guide details {
  border: 1px solid #d5e4d9;
  border-radius: 10px;
  margin: 12px 0;
  padding: 12px 16px;
  background: #fff;
}
#ethiopian-diabetes-guide summary {
  color: #176b45;
  font-weight: bold;
  cursor: pointer;
  font-size: 17px;
}
#ethiopian-diabetes-guide h3 {
  color: #176b45;
}
#ethiopian-diabetes-guide .notice {
  background: #fff4df;
  padding: 12px;
  border-left: 4px solid #d99a25;
  border-radius: 6px;
}
#ethiopian-diabetes-guide table {
  border-collapse: collapse;
  width: 100%;
  margin: 12px 0;
}
#ethiopian-diabetes-guide th,
#ethiopian-diabetes-guide td {
  border: 1px solid #ccd9cf;
  padding: 9px;
  text-align: left;
}
#ethiopian-diabetes-guide th {
  background: #eaf5ed;
}
</style>

<section id="ethiopian-diabetes-guide">

<h2>ETHIOPIAN NUTRITION AND DIABETES EDUCATION GUIDE</h2>

<div class="guide-intro">
<p><strong>Fayyaa Fi Nyaata by Abayworld</strong></p>
<p>Prepared for health education by a Medical Laboratory Professional.</p>
<p>This guide explains how people living with diabetes can make healthier food choices using familiar Ethiopian foods. It gives special attention to teff, injera, legumes, vegetables, fruits, and traditional eating habits.</p>
<p><strong>Important:</strong> This is general education, not a personal treatment plan. Food requirements differ between individuals.</p>
</div>

<details open>
<summary>1. Understanding Diabetes</summary>
<h3>What is diabetes?</h3>
<p>Diabetes is a condition in which blood glucose (blood sugar) becomes higher than normal. Glucose is an important source of energy, and insulin helps glucose enter the body's cells.</p>
<p>In type 1 diabetes, the body produces little or no insulin. In type 2 diabetes, the body does not use insulin effectively and may not produce enough. Gestational diabetes develops during pregnancy.</p>
<h3>Common symptoms</h3>
<ul>
<li>Frequent urination.</li>
<li>Excessive thirst.</li>
<li>Increased hunger.</li>
<li>Unexplained weight loss.</li>
<li>Blurred vision.</li>
<li>Slow healing of wounds.</li>
<li>Unusual tiredness.</li>
</ul>
<p>Some people with type 2 diabetes have no obvious symptoms. Testing is important for diagnosis.</p>
</details>

<details>
<summary>2. How Food Affects Blood Glucose</summary>
<p>Food contains carbohydrates, proteins, and fats. Carbohydrates have the most direct effect on blood glucose because digestion breaks many of them down into glucose.</p>
<p>Examples of carbohydrate-containing Ethiopian foods include injera, bread, rice, potatoes, maize, kocho, and fruit.</p>
<h3>Healthy eating principles</h3>
<ul>
<li>Pay attention to the amount of carbohydrate eaten.</li>
<li>Choose high-fibre foods more often.</li>
<li>Combine carbohydrate foods with vegetables and protein.</li>
<li>Limit sugary drinks and sweets.</li>
<li>Follow a consistent meal plan suited to your treatment.</li>
</ul>
</details>

<details>
<summary>3. Ethiopian Food Groups</summary>
<p>Ethiopian meals include many nutritious traditional foods. A balanced diet can include:</p>
<ul>
<li><strong>Grains and staples:</strong> teff, barley, wheat, maize, rice, and sorghum.</li>
<li><strong>Legumes:</strong> shiro, lentils, chickpeas, beans, and peas.</li>
<li><strong>Vegetables:</strong> gomen, cabbage, carrots, tomatoes, and other seasonal vegetables.</li>
<li><strong>Fruits:</strong> oranges, papaya, avocado, bananas, and mangoes.</li>
<li><strong>Protein foods:</strong> eggs, fish, poultry, and lean meat.</li>
<li><strong>Dairy:</strong> milk and plain yoghurt.</li>
</ul>
<p>Eating a variety of foods helps provide fibre, vitamins, minerals, and protein.</p>
</details>

<details>
<summary>4. Teff and Injera for People with Diabetes</summary>
<h3>Can a person with diabetes eat teff injera?</h3>
<p>Yes. Teff injera can be part of a diabetes-friendly eating pattern. Teff contains fibre and nutrients, but injera still contains carbohydrates and can raise blood glucose.</p>
<h3>Practical advice</h3>
<ul>
<li>Pay attention to the size and number of injera portions.</li>
<li>Eat injera with vegetable dishes and protein-rich foods.</li>
<li>Choose whole-grain teff injera when available.</li>
<li>Avoid making injera the only food on your plate.</li>
<li>Monitor your blood glucose to understand your own response.</li>
</ul>
<p><strong>Example:</strong> Injera with gomen and shiro can provide a combination of carbohydrate, fibre, and plant protein.</p>
<p class="notice">There is no single injera portion suitable for everyone. Your portion depends on your glucose results, activity, medicines, and individual nutrition needs.</p>
</details>

<details>
<summary>5. Other Ethiopian Staple Foods</summary>
<p>Other common staples include maize, wheat, barley, rice, sorghum, kocho, potatoes, and sweet potatoes.</p>
<p>These foods can also increase blood glucose because they contain carbohydrates.</p>
<h3>Healthy practices</h3>
<ul>
<li>Control portions rather than eating unlimited amounts.</li>
<li>Choose less-refined, higher-fibre options when possible.</li>
<li>Combine staples with vegetables and protein.</li>
<li>Be aware that eating several starches together increases the total carbohydrate in a meal.</li>
<li>Adjust portions according to your meal plan.</li>
</ul>
</details>

<details>
<summary>6. Shiro, Lentils, Beans, and Peas</summary>
<p>Legumes are important in Ethiopian cooking. Shiro, misir wot, kik wot, beans, and peas provide plant protein and fibre.</p>
<h3>Why they are useful</h3>
<ul>
<li>They provide protein.</li>
<li>They contain dietary fibre.</li>
<li>They can help make meals satisfying.</li>
<li>They can be affordable sources of nutrition.</li>
</ul>
<p>Remember that legumes also contain carbohydrates. Consider the total amount of shiro or other legumes alongside injera or bread.</p>
<p>Use moderate amounts of oil and salt when preparing wot.</p>
</details>

<details>
<summary>7. Vegetables and Diabetes</summary>
<p>Vegetables are an important part of a healthy eating plan.</p>
<h3>Examples of Ethiopian vegetables</h3>
<ul>
<li>Gomen (collard greens).</li>
<li>Cabbage.</li>
<li>Tomatoes.</li>
<li>Carrots.</li>
<li>Cucumber.</li>
<li>Green peppers.</li>
<li>Spinach and other leafy greens.</li>
<li>Cauliflower and broccoli, where available.</li>
</ul>
<p>Choose a variety of vegetables. Non-starchy vegetables can fill about half of a balanced meal plate.</p>
<p>Prepare vegetables with moderate oil and salt. Avoid relying only on deep-fried vegetables.</p>
</details>

<details>
<summary>8. Fruits and Diabetes</summary>
<p>Whole fruits contain natural sugars, fibre, vitamins, and minerals. People with diabetes do not necessarily need to avoid all fruits.</p>
<h3>Common fruit choices</h3>
<ul>
<li>Orange.</li>
<li>Papaya.</li>
<li>Apple.</li>
<li>Guava.</li>
<li>Avocado.</li>
<li>Banana.</li>
<li>Mango.</li>
</ul>
<h3>Healthy fruit habits</h3>
<ul>
<li>Prefer whole fruit instead of juice.</li>
<li>Pay attention to serving size.</li>
<li>Spread fruit portions throughout the day if appropriate.</li>
<li>Remember that dried fruit and fruit juice can contain concentrated amounts of sugar.</li>
</ul>
</details>

<details>
<summary>9. Eggs, Milk, Fish, and Meat</summary>
<p>Protein foods help maintain body tissues and make meals satisfying.</p>
<ul>
<li><strong>Eggs:</strong> A useful source of protein.</li>
<li><strong>Fish:</strong> Provides protein and, in some varieties, healthy fats.</li>
<li><strong>Chicken:</strong> Choose lean preparations where possible.</li>
<li><strong>Lean meat:</strong> Eat moderate portions.</li>
<li><strong>Milk:</strong> Contains protein and carbohydrates.</li>
<li><strong>Plain yoghurt:</strong> Can be a useful option without added sugar.</li>
</ul>
<p>Limit processed meats and choose cooking methods such as boiling, grilling, or baking more often than deep-frying.</p>
</details>

<details>
<summary>10. Oils, Fats, and Salt</summary>
<p>Fat is part of a healthy diet, but large amounts can increase calorie intake. Too much salt can contribute to high blood pressure.</p>
<h3>Practical recommendations</h3>
<ul>
<li>Use cooking oil in moderate amounts.</li>
<li>Choose unsaturated fats more often.</li>
<li>Limit frequent consumption of deep-fried foods.</li>
<li>Reduce excess salt in wot and other meals.</li>
<li>Limit highly processed foods when possible.</li>
</ul>
<p>People with diabetes should also pay attention to blood pressure and cardiovascular health.</p>
</details>

<details>
<summary>11. Drinks, Coffee, Tea, and Alcohol</summary>
<h3>Recommended everyday drinks</h3>
<ul>
<li>Safe drinking water.</li>
<li>Unsweetened coffee.</li>
<li>Unsweetened tea.</li>
</ul>
<p>Limit soft drinks, sweetened coffee, sweet tea, energy drinks, and packaged sugary juices.</p>
<p>Alcohol can affect blood glucose, especially in people using insulin or certain diabetes medicines. Discuss alcohol use with a healthcare professional. Avoid drinking alcohol on an empty stomach.</p>
</details>

<details>
<summary>12. Meal Timing, Breakfast, and Snacks</summary>
<p>Meal timing should match your diabetes medicines, daily activities, and personal needs.</p>
<h3>Helpful habits</h3>
<ul>
<li>Do not skip meals if your medicines can cause low blood glucose.</li>
<li>Plan meals at regular times when recommended by your healthcare team.</li>
<li>Choose nutritious snacks when needed.</li>
<li>Avoid frequent sugary snacks and drinks.</li>
</ul>
<h3>Possible snack ideas</h3>
<ul>
<li>A small portion of whole fruit.</li>
<li>Plain yoghurt without added sugar.</li>
<li>A small portion of unsalted nuts.</li>
<li>A boiled egg.</li>
</ul>
</details>

<details>
<summary>13. The Balanced Plate Method</summary>
<p>The plate method is a simple way to plan many main meals.</p>
<table>
<tr><th>Plate section</th><th>Food examples</th></tr>
<tr><td>Half the plate</td><td>Non-starchy vegetables such as gomen, cabbage, and salad.</td></tr>
<tr><td>One quarter</td><td>Protein such as fish, egg, chicken, or legumes.</td></tr>
<tr><td>One quarter</td><td>Carbohydrate such as injera, rice, or another staple.</td></tr>
</table>
<p>This is a general guide, not a fixed prescription. Injera portions can be difficult to measure on a plate, so use your meal plan and glucose monitoring to guide the amount.</p>
</details>

<details>
<summary>14. Religious Fasting and Diabetes</summary>
<p>Religious fasting may involve changes in meal timing and food choices. People with diabetes can face risks of low or high blood glucose, dehydration, and complications during fasting.</p>
<h3>Before fasting</h3>
<ul>
<li>Discuss fasting with your healthcare professional in advance.</li>
<li>Review medicines and meal timing with the prescriber.</li>
<li>Ask whether fasting is safe for your health situation.</li>
<li>Plan appropriate meals and hydration during permitted hours.</li>
</ul>
<p>Do not change or stop diabetes medicine without professional advice. People at high risk may be advised not to fast.</p>
</details>

<details>
<summary>15. Physical Activity and Blood Glucose</summary>
<p>Regular physical activity can improve insulin sensitivity, support heart health, and help manage blood glucose.</p>
<h3>Examples</h3>
<ul>
<li>Walking.</li>
<li>Gardening.</li>
<li>Household activities.</li>
<li>Safe cycling.</li>
<li>Appropriate strength exercises.</li>
</ul>
<p>Many adults can aim for at least 150 minutes of moderate activity each week, if medically appropriate. Start gradually if you are not active.</p>
<p>People using insulin or medicines that can cause low blood glucose should ask how to prevent hypoglycaemia during exercise.</p>
</details>

<details>
<summary>16. Food Safety, Affordability, and Access</summary>
<p>Healthy eating does not always require expensive foods. Many traditional Ethiopian foods can support a balanced diet.</p>
<h3>Affordable choices</h3>
<ul>
<li>Seasonal vegetables.</li>
<li>Lentils and beans.</li>
<li>Eggs when affordable.</li>
<li>Locally available whole grains.</li>
<li>Safe drinking water.</li>
</ul>
<h3>Food safety</h3>
<ul>
<li>Wash vegetables and fruits with safe water.</li>
<li>Cook meat and eggs thoroughly.</li>
<li>Store food safely.</li>
<li>Keep raw and cooked foods separate.</li>
<li>Use clean preparation surfaces.</li>
</ul>
</details>

<details>
<summary>17. Blood Glucose, FBS, and HbA1c</summary>
<p>Laboratory testing helps healthcare professionals assess glucose levels and monitor diabetes.</p>
<h3>Fasting Blood Sugar (FBS)</h3>
<p>FBS measures blood glucose after a period of fasting, usually at least eight hours. It is used in diabetes screening, diagnosis, and monitoring.</p>
<h3>HbA1c</h3>
<p>HbA1c reflects average blood glucose over approximately the previous two to three months. It is useful for monitoring long-term glucose control.</p>
<h3>Oral Glucose Tolerance Test (OGTT)</h3>
<p>OGTT measures the body's response to a glucose drink and is used in specific diagnostic situations, including pregnancy.</p>
<p class="notice">Laboratory results must be interpreted using appropriate clinical guidelines and the patient's circumstances. Anaemia, haemoglobin variants, pregnancy, and some other conditions can affect HbA1c interpretation.</p>
</details>

<details>
<summary>18. Hypoglycaemia and Sick-Day Nutrition</summary>
<h3>What is hypoglycaemia?</h3>
<p>Hypoglycaemia means blood glucose is lower than normal. A common threshold is below 70 mg/dL (3.9 mmol/L).</p>
<h3>Possible symptoms</h3>
<ul>
<li>Sweating.</li>
<li>Shaking.</li>
<li>Hunger.</li>
<li>Dizziness.</li>
<li>Confusion.</li>
<li>Fast heartbeat.</li>
</ul>
<h3>What to do if the person is awake and able to swallow</h3>
<p>Use the 15–15 approach: take about 15 grams of fast-acting carbohydrate, wait 15 minutes, and check blood glucose again if possible. Repeat if still low. Examples include glucose tablets or an appropriate measured amount of sugary drink.</p>
<p>If the person is unconscious, having a seizure, or unable to swallow, do not give food or drink by mouth. Seek emergency medical help immediately. Use prescribed glucagon if available and someone is trained to give it.</p>
<h3>During illness</h3>
<p>Illness can raise or lower glucose. Follow your clinician's sick-day plan, monitor glucose more often, maintain fluids, and seek medical advice if unable to eat or drink, vomiting repeatedly, or experiencing severe symptoms. Do not stop prescribed insulin without medical advice.</p>
</details>

<details>
<summary>19. Ethiopian Meal Examples and a Seven-Day Plan</summary>
<p>The following is an example for education, not an individualized prescription. Adjust food portions and meal timing with a dietitian or healthcare professional.</p>
<table>
<tr><th>Day</th><th>Breakfast</th><th>Lunch</th><th>Dinner</th></tr>
<tr><td>1</td><td>Boiled egg and vegetables</td><td>Teff injera, shiro, gomen</td><td>Vegetable stew and beans</td></tr>
<tr><td>2</td><td>Plain yoghurt and fruit</td><td>Injera, misir wot, cabbage</td><td>Fish and vegetables</td></tr>
<tr><td>3</td><td>Egg and whole-grain bread</td><td>Injera, kik wot, salad</td><td>Lentils and vegetables</td></tr>
<tr><td>4</td><td>Unsweetened porridge</td><td>Teff injera, chicken, gomen</td><td>Bean stew and vegetables</td></tr>
<tr><td>5</td><td>Plain yoghurt and nuts</td><td>Injera, shiro, cabbage</td><td>Egg and vegetable stew</td></tr>
<tr><td>6</td><td>Boiled egg and fruit</td><td>Injera, fish, salad</td><td>Lentils and vegetables</td></tr>
<tr><td>7</td><td>Whole-grain bread and egg</td><td>Injera, beans, gomen</td><td>Vegetable stew and protein</td></tr>
</table>
<h3>Simple recipes</h3>
<p><strong>Gomen:</strong> Wash leafy greens, chop them, and cook with onion, garlic, and a moderate amount of oil and salt.</p>
<p><strong>Misir wot:</strong> Cook lentils with onion, garlic, and berbere using moderate oil. Serve with vegetables and an appropriate injera portion.</p>
<p><strong>Shiro:</strong> Prepare shiro with onion, garlic, water, and moderate oil. Combine it with vegetables and a suitable staple portion.</p>
<p>Individual portions should reflect glucose readings, medicines, activity, and nutritional needs.</p>
</details>

<details>
<summary>20. Key Messages, Follow-up, and References</summary>
<h3>Key messages</h3>
<ul>
<li>People with diabetes can often enjoy traditional Ethiopian foods.</li>
<li>Teff injera can be included, but portion size matters.</li>
<li>Combine staples with vegetables and protein.</li>
<li>Eat whole fruit rather than relying on juice.</li>
<li>Limit sugary drinks and excess salt.</li>
<li>Stay physically active when safe.</li>
<li>Monitor blood glucose as advised.</li>
<li>Attend regular healthcare follow-up.</li>
<li>Never stop or change prescribed diabetes medicines without professional advice.</li>
</ul>
<h3>Suggested reliable learning resources</h3>
<ul>
<li>World Health Organization (WHO): Diabetes information and healthy diet guidance.</li>
<li>International Diabetes Federation (IDF): Diabetes education and resources.</li>
<li>American Diabetes Association (ADA): Standards of Care in Diabetes.</li>
<li>Local Ethiopian Ministry of Health and healthcare professional guidance.</li>
</ul>
<p><strong>Educational disclaimer:</strong> This guide is for general health education only. It does not replace diagnosis, medical advice, individualized nutrition care, or prescribed treatment.</p>
<p><strong>Prepared for:</strong> Fayyaa Fi Nyaata by Abayworld</p>
<p><strong>Professional credit:</strong> Medical Laboratory Professional</p>
</details>

</section>

