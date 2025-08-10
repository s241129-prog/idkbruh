<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Depression Survey & Diagnosis</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* Custom font for a clean look */
        body {
            font-family: 'Inter', sans-serif;
        }
    </style>
</head>
<body class="bg-gradient-to-br from-purple-400 via-pink-500 to-red-500 min-h-screen flex items-center justify-center p-4">
    <div class="bg-white p-8 rounded-xl shadow-2xl w-full max-w-2xl">
        <h1 class="text-3xl font-bold text-center text-gray-800 mb-8">Depression Survey</h1>

        <form id="surveyForm" class="space-y-6">
            <!-- Age -->
            <div>
                <label for="age" class="block text-sm font-medium text-gray-700 mb-1">Age</label>
                <input type="number" id="age" name="Age" placeholder="e.g., 30" min="1" max="120" required
                       class="mt-1 block w-full px-4 py-2 border border-gray-300 rounded-lg shadow-sm focus:ring-purple-500 focus:border-purple-500 sm:text-sm">
            </div>

            <!-- Gender -->
            <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">Gender</label>
                <div class="mt-1 flex flex-wrap gap-4">
                    <div class="flex items-center">
                        <input type="radio" id="genderMale" name="Gender" value="Male" required
                               class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300">
                        <label for="genderMale" class="ml-2 block text-sm text-gray-700">Male</label>
                    </div>
                    <div class="flex items-center">
                        <input type="radio" id="genderFemale" name="Gender" value="Female"
                               class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300">
                        <label for="genderFemale" class="ml-2 block text-sm text-gray-700">Female</label>
                    </div>
                </div>
            </div>

            <!-- Profession -->
            <div>
                <label for="profession" class="block text-sm font-medium text-gray-700 mb-1">Profession</label>
                <select id="profession" name="Profession" required
                        class="mt-1 block w-full px-4 py-2 border border-gray-300 rounded-lg shadow-sm focus:ring-purple-500 focus:border-purple-500 sm:text-sm">
                    <option value="">Select...</option>
                    <option value="Student">Student</option>
                    <option value="Employee">Employee</option>
                    <option value="Others">Others</option>
                </select>
            </div>

            <!-- Marital Status -->
            <div>
                <label for="maritalStatus" class="block text-sm font-medium text-gray-700 mb-1">Marital Status</label>
                <select id="maritalStatus" name="MaritalStatus" required
                        class="mt-1 block w-full px-4 py-2 border border-gray-300 rounded-lg shadow-sm focus:ring-purple-500 focus:border-purple-500 sm:text-sm">
                    <option value="">Select...</option>
                    <option value="Single">Single</option>
                    <option value="Married">Married</option>
                    <option value="Divorced">Divorced</option>
                </select>
            </div>

            <!-- Yes/No Questions -->
            <div class="space-y-4">
                <!-- SatisfiedLife -->
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">Are you satisfied with your life?</label>
                    <div class="mt-1 flex flex-wrap gap-4">
                        <div class="flex items-center"><input type="radio" id="satisfiedLifeYes" name="SatisfiedLife" value="Yes" required class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="satisfiedLifeYes" class="ml-2 block text-sm text-gray-700">Yes</label></div>
                        <div class="flex items-center"><input type="radio" id="satisfiedLifeNo" name="SatisfiedLife" value="No" class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="satisfiedLifeNo" class="ml-2 block text-sm text-gray-700">No</label></div>
                    </div>
                </div>
                <!-- DroppedActivities -->
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">Have you dropped activities you used to enjoy?</label>
                    <div class="mt-1 flex flex-wrap gap-4">
                        <div class="flex items-center"><input type="radio" id="droppedActivitiesYes" name="DroppedActivities" value="Yes" required class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="droppedActivitiesYes" class="ml-2 block text-sm text-gray-700">Yes</label></div>
                        <div class="flex items-center"><input type="radio" id="droppedActivitiesNo" name="DroppedActivities" value="No" class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="droppedActivitiesNo" class="ml-2 block text-sm text-gray-700">No</label></div>
                    </div>
                </div>
                <!-- FeelLifeEmpty -->
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">Do you feel your life is empty?</label>
                    <div class="mt-1 flex flex-wrap gap-4">
                        <div class="flex items-center"><input type="radio" id="feelLifeEmptyYes" name="FeelLifeEmpty" value="Yes" required class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="feelLifeEmptyYes" class="ml-2 block text-sm text-gray-700">Yes</label></div>
                        <div class="flex items-center"><input type="radio" id="feelLifeEmptyNo" name="FeelLifeEmpty" value="No" class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="feelLifeEmptyNo" class="ml-2 block text-sm text-gray-700">No</label></div>
                    </div>
                </div>
                <!-- Bored -->
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">Do you often feel bored?</label>
                    <div class="mt-1 flex flex-wrap gap-4">
                        <div class="flex items-center"><input type="radio" id="boredYes" name="Bored" value="Yes" required class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="boredYes" class="ml-2 block text-sm text-gray-700">Yes</label></div>
                        <div class="flex items-center"><input type="radio" id="boredNo" name="Bored" value="No" class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="boredNo" class="ml-2 block text-sm text-gray-700">No</label></div>
                    </div>
                </div>
                <!-- FeelHelpless -->
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">Do you feel helpless?</label>
                    <div class="mt-1 flex flex-wrap gap-4">
                        <div class="flex items-center"><input type="radio" id="feelHelplessYes" name="FeelHelpless" value="Yes" required class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="feelHelplessYes" class="ml-2 block text-sm text-gray-700">Yes</label></div>
                        <div class="flex items-center"><input type="radio" id="feelHelplessNo" name="FeelHelpless" value="No" class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="feelHelplessNo" class="ml-2 block text-sm text-gray-700">No</label></div>
                    </div>
                </div>
                <!-- AfraidBadHappening -->
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">Are you afraid that something bad will happen to you?</label>
                    <div class="mt-1 flex flex-wrap gap-4">
                        <div class="flex items-center"><input type="radio" id="afraidBadHappeningYes" name="AfraidBadHappening" value="Yes" required class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="afraidBadHappeningYes" class="ml-2 block text-sm text-gray-700">Yes</label></div>
                        <div class="flex items-center"><input type="radio" id="afraidBadHappeningNo" name="AfraidBadHappening" value="No" class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="afraidBadHappeningNo" class="ml-2 block text-sm text-gray-700">No</label></div>
                    </div>
                </div>
                <!-- HopefulAboutFuture -->
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">Are you hopeful about the future?</label>
                    <div class="mt-1 flex flex-wrap gap-4">
                        <div class="flex items-center"><input type="radio" id="hopefulAboutFutureYes" name="HopefulAboutFuture" value="Yes" required class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="hopefulAboutFutureYes" class="ml-2 block text-sm text-gray-700">Yes</label></div>
                        <div class="flex items-center"><input type="radio" id="hopefulAboutFutureNo" name="HopefulAboutFuture" value="No" class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="hopefulAboutFutureNo" class="ml-2 block text-sm text-gray-700">No</label></div>
                    </div>
                </div>
                <!-- SpendTimeHappily -->
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">Do you spend time happily?</label>
                    <div class="mt-1 flex flex-wrap gap-4">
                        <div class="flex items-center"><input type="radio" id="spendTimeHappilyYes" name="SpendTimeHappily" value="Yes" required class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="spendTimeHappilyYes" class="ml-2 block text-sm text-gray-700">Yes</label></div>
                        <div class="flex items-center"><input type="radio" id="spendTimeHappilyNo" name="SpendTimeHappily" value="No" class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="spendTimeHappilyNo" class="ml-2 block text-sm text-gray-700">No</label></div>
                    </div>
                </div>
                <!-- FeelEnergy -->
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">Do you feel full of energy?</label>
                    <div class="mt-1 flex flex-wrap gap-4">
                        <div class="flex items-center"><input type="radio" id="feelEnergyYes" name="FeelEnergy" value="Yes" required class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="feelEnergyYes" class="ml-2 block text-sm text-gray-700">Yes</label></div>
                        <div class="flex items-center"><input type="radio" id="feelEnergyNo" name="FeelEnergy" value="No" class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="feelEnergyNo" class="ml-2 block text-sm text-gray-700">No</label></div>
                    </div>
                </div>
                <!-- PreferStayHome -->
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">Do you prefer to stay home rather than going out and doing new things?</label>
                    <div class="mt-1 flex flex-wrap gap-4">
                        <div class="flex items-center"><input type="radio" id="preferStayHomeYes" name="PreferStayHome" value="Yes" required class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="preferStayHomeYes" class="ml-2 block text-sm text-gray-700">Yes</label></div>
                        <div class="flex items-center"><input type="radio" id="preferStayHomeNo" name="PreferStayHome" value="No" class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="preferStayHomeNo" class="ml-2 block text-sm text-gray-700">No</label></div>
                    </div>
                </div>
                <!-- MemoryLoss -->
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">Do you have problems with memory loss?</label>
                    <div class="mt-1 flex flex-wrap gap-4">
                        <div class="flex items-center"><input type="radio" id="memoryLossYes" name="MemoryLoss" value="Yes" required class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="memoryLossYes" class="ml-2 block text-sm text-gray-700">Yes</label></div>
                        <div class="flex items-center"><input type="radio" id="memoryLossNo" name="MemoryLoss" value="No" class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="memoryLossNo" class="ml-2 block text-sm text-gray-700">No</label></div>
                    </div>
                </div>
                <!-- ConsiderWorthless -->
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">Do you consider yourself worthless?</label>
                    <div class="mt-1 flex flex-wrap gap-4">
                        <div class="flex items-center"><input type="radio" id="considerWorthlessYes" name="ConsiderWorthless" value="Yes" required class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="considerWorthlessYes" class="ml-2 block text-sm text-gray-700">Yes</label></div>
                        <div class="flex items-center"><input type="radio" id="considerWorthlessNo" name="ConsiderWorthless" value="No" class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="considerWorthlessNo" class="ml-2 block text-sm text-gray-700">No</label></div>
                    </div>
                </div>
                <!-- CryMostOfTheTime -->
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">Do you cry most of the time?</label>
                    <div class="mt-1 flex flex-wrap gap-4">
                        <div class="flex items-center"><input type="radio" id="cryMostOfTheTimeYes" name="CryMostOfTheTime" value="Yes" required class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="cryMostOfTheTimeYes" class="ml-2 block text-sm text-gray-700">Yes</label></div>
                        <div class="flex items-center"><input type="radio" id="cryMostOfTheTimeNo" name="CryMostOfTheTime" value="No" class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="cryMostOfTheTimeNo" class="ml-2 block text-sm text-gray-700">No</label></div>
                    </div>
                </div>
                <!-- FeelingReduceAppetiteAndLosingWeight -->
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">Are you feeling reduced appetite and losing weight?</label>
                    <div class="mt-1 flex flex-wrap gap-4">
                        <div class="flex items-center"><input type="radio" id="reduceAppetiteYes" name="FeelingReduceAppetiteAndLosingWeight" value="Yes" required class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="reduceAppetiteYes" class="ml-2 block text-sm text-gray-700">Yes</label></div>
                        <div class="flex items-center"><input type="radio" id="reduceAppetiteNo" name="FeelingReduceAppetiteAndLosingWeight" value="No" class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="reduceAppetiteNo" class="ml-2 block text-sm text-gray-700">No</label></div>
                    </div>
                </div>
                <!-- SituationHopeless -->
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">Do you feel your situation is hopeless?</label>
                    <div class="mt-1 flex flex-wrap gap-4">
                        <div class="flex items-center"><input type="radio" id="situationHopelessYes" name="SituationHopeless" value="Yes" required class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="situationHopelessYes" class="ml-2 block text-sm text-gray-700">Yes</label></div>
                        <div class="flex items-center"><input type="radio" id="situationHopelessNo" name="SituationHopeless" value="No" class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="situationHopelessNo" class="ml-2 block text-sm text-gray-700">No</label></div>
                    </div>
                </div>
                <!-- PeopleBetterThanYou -->
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">Do you feel others are better than you?</label>
                    <div class="mt-1 flex flex-wrap gap-4">
                        <div class="flex items-center"><input type="radio" id="peopleBetterThanYouYes" name="PeopleBetterThanYou" value="Yes" required class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="peopleBetterThanYouYes" class="ml-2 block text-sm text-gray-700">Yes</label></div>
                        <div class="flex items-center"><input type="radio" id="peopleBetterThanYouNo" name="PeopleBetterThanYou" value="No" class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="peopleBetterThanYouNo" class="ml-2 block text-sm text-gray-700">No</label></div>
                    </div>
                </div>
                <!-- OthersWouldBetterYouDied -->
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">Do you feel others would be better off if you died?</label>
                    <div class="mt-1 flex flex-wrap gap-4">
                        <div class="flex items-center"><input type="radio" id="othersBetterYouDiedYes" name="OthersWouldBetterYouDied" value="Yes" required class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="othersBetterYouDiedYes" class="ml-2 block text-sm text-gray-700">Yes</label></div>
                        <div class="flex items-center"><input type="radio" id="othersBetterYouDiedNo" name="OthersWouldBetterYouDied" value="No" class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="othersBetterYouDiedNo" class="ml-2 block text-sm text-gray-700">No</label></div>
                    </div>
                </div>
            </div>

            <!-- Three-option questions -->
            <div class="space-y-4">
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">Are you avoiding social gatherings?</label>
                    <div class="mt-1 flex flex-wrap gap-4">
                        <div class="flex items-center"><input type="radio" id="avoidingSocialMost" name="AvoidingSocialGatherings" value="Most of the times" required class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="avoidingSocialMost" class="ml-2 block text-sm text-gray-700">Most of the times</label></div>
                        <div class="flex items-center"><input type="radio" id="avoidingSocialSometimes" name="AvoidingSocialGatherings" value="Sometimes" class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="avoidingSocialSometimes" class="ml-2 block text-sm text-gray-700">Sometimes</label></div>
                        <div class="flex items-center"><input type="radio" id="avoidingSocialNotAtAll" name="AvoidingSocialGatherings" value="Not at all" class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="avoidingSocialNotAtAll" class="ml-2 block text-sm text-gray-700">Not at all</label></div>
                    </div>
                </div>
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">Do you sleep well?</label>
                    <div class="mt-1 flex flex-wrap gap-4">
                        <div class="flex items-center"><input type="radio" id="sleepWellMost" name="SleepWell" value="Most of the times" required class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="sleepWellMost" class="ml-2 block text-sm text-gray-700">Most of the times</label></div>
                        <div class="flex items-center"><input type="radio" id="sleepWellSometimes" name="SleepWell" value="Sometimes" class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="sleepWellSometimes" class="ml-2 block text-sm text-gray-700">Sometimes</label></div>
                        <div class="flex items-center"><input type="radio" id="sleepWellNotAtAll" name="SleepWell" value="Not at all" class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="sleepWellNotAtAll" class="ml-2 block text-sm text-gray-700">Not at all</label></div>
                    </div>
                </div>
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">Do you feel bad and guilty?</label>
                    <div class="mt-1 flex flex-wrap gap-4">
                        <div class="flex items-center"><input type="radio" id="feelBadGuiltyMost" name="FeelBadAndGuilty" value="Most of the times" required class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="feelBadGuiltyMost" class="ml-2 block text-sm text-gray-700">Most of the times</label></div>
                        <div class="flex items-center"><input type="radio" id="feelBadGuiltySometimes" name="FeelBadAndGuilty" value="Sometimes" class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="feelBadGuiltySometimes" class="ml-2 block text-sm text-gray-700">Sometimes</label></div>
                        <div class="flex items-center"><input type="radio" id="feelBadGuiltyNotAtAll" name="FeelBadAndGuilty" value="Not at all" class="focus:ring-purple-500 h-4 w-4 text-purple-600 border-gray-300"><label for="feelBadGuiltyNotAtAll" class="ml-2 block text-sm text-gray-700">Not at all</label></div>
                    </div>
                </div>
            </div>

            <div>
                <button type="submit"
                        class="w-full flex justify-center py-2 px-4 border border-transparent rounded-lg shadow-sm text-sm font-medium text-white bg-purple-600 hover:bg-purple-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-purple-500 transition duration-150 ease-in-out">
                    Submit Survey
                </button>
            </div>
        </form>

        <!-- Prediction Result -->
        <div class="mt-8 pt-6 border-t border-gray-200">
            <h2 class="text-xl font-bold text-gray-800 mb-4">Depression Prediction</h2>
            <p class="text-sm text-gray-600 mb-2">Does the model think you have depression (may not be 100% accurate, reference only!)</p>
            <div id="predictionResult" class="p-3 bg-blue-100 border border-blue-400 text-blue-700 rounded-lg text-center font-bold text-lg">
                Please submit the survey to see the prediction.
            </div>
        </div>

    </div>

    <script>
        // Get elements
        const surveyForm = document.getElementById('surveyForm');
        const predictionResultDiv = document.getElementById('predictionResult');

        // --- Simulated Prediction Logic ---
        /**
         * Simulates a depression prediction based on selected survey answers.
         * This is a simplified heuristic and NOT the actual machine learning model.
         * @param {Object} formData - The collected form data.
         * @returns {string} "Yes" if likely depression, "No" otherwise.
         */
        function simulateDepressionPrediction(formData) {
            // Define conditions that might indicate depression based on common symptoms
            const highRiskConditions = [
                formData.FeelLifeEmpty === 'Yes',
                formData.Bored === 'Yes',
                formData.ConsiderWorthless === 'Yes',
                formData.SituationHopeless === 'Yes',
                formData.OthersWouldBetterYouDied === 'Yes',
                formData.DroppedActivities === 'Yes',
                formData.PreferStayHome === 'Yes',
                formData.CryMostOfTheTime === 'Yes',
                formData.FeelingReduceAppetiteAndLosingWeight === 'Yes',
                formData.FeelBadAndGuilty === 'Most of the times' || formData.FeelBadAndGuilty === 'Sometimes',
                formData.SleepWell === 'Most of the times' || formData.SleepWell === 'Sometimes', // Assuming poor sleep indicates risk
                formData.AvoidingSocialGatherings === 'Most of the times' || formData.AvoidingSocialGatherings === 'Sometimes',
            ];

            // Count how many high-risk conditions are met
            const riskCount = highRiskConditions.filter(condition => condition).length;

            // Simple heuristic: if a certain number of risk factors are present, predict 'Yes'
            // This threshold can be adjusted for a different simulation behavior.
            if (riskCount >= 4) { // Example threshold
                return "Yes";
            } else {
                return "No";
            }
        }

        // --- Survey Form Submission ---
        surveyForm.addEventListener('submit', async function(event) {
            event.preventDefault(); // This is crucial to stop the browser's default form submission

            console.log("Form submitted. Preventing default behavior.");

            const formData = new FormData(surveyForm);
            const data = {};
            for (let [key, value] of formData.entries()) {
                data[key] = value;
            }

            // Run the simulated prediction
            const prediction = simulateDepressionPrediction(data);
            data.PredictionResult = prediction; // Add prediction to data (local use only now)

            console.log('Survey Data Collected:', data);

            // Display the prediction result
            predictionResultDiv.textContent = prediction;
            if (prediction === "Yes") {
                predictionResultDiv.classList.remove('bg-blue-100', 'text-blue-700');
                predictionResultDiv.classList.add('bg-red-100', 'text-red-700');
            } else {
                predictionResultDiv.classList.remove('bg-red-100', 'text-red-700');
                predictionResultDiv.classList.add('bg-blue-100', 'text-blue-700');
            }
            // No Google Sheet integration code here.
            // No chatbot code here.
        });
    </script>
</body>
</html>
