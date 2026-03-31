<template>
	<div>
		<ScoreBoard :winCount="winCount" :loseCount="loseCount" />
		<template v-if="answers && answers.length">
			<h1 v-html="question"></h1>

			<template v-for="(answer, index) in answers" v-bind:key="index">
				<input
					:disabled="answerSubmitted"
					type="radio"
					name="options"
					:value="answer"
					v-model="chosenAnswer"
				/>
				<label v-html="answer"></label><br />
			</template>
			<button
				v-if="!answerSubmitted"
				@click="submitAnswer()"
				class="send"
				type="button"
			>
				Send
			</button>
		</template>
	</div>
	<section v-if="answerSubmitted" class="result">
		<h4
			v-if="chosenAnswer == correctAnswer"
			v-html="
				'&#9989; Congratulations, the answer ' + correctAnswer + ' is correct.'
			"
		></h4>
		<h4
			v-else
			v-html="
				'&#10060; I`m sorry, you picked the wrong answer. The corretot answer is: ' +
				correctAnswer
			"
		></h4>
		<button @click="fetchData" class="send" type="button">Next question</button>
	</section>
</template>

<script>
import ScoreBoard from "./components/ScoreBoard.vue";
export default {
	name: "App",
	components: {
		ScoreBoard,
	},
	data() {
		return {
			posts: [],
			isLoading: true,
			error: null,
			question: undefined,
			incorrectAnswers: undefined,
			correctAnswer: undefined,
			chosenAnswer: undefined,
			answerSubmitted: false,
			winCount: 0,
			loseCount: 0,
		};
	},

	computed: {
		answers() {
			if (!this.incorrectAnswers) return [];
			let answers = [...this.incorrectAnswers];
			answers.splice(
				Math.floor(Math.random() * (answers.length + 1)),
				0,
				this.correctAnswer,
			);
			return answers;
		},
	},

	created() {
		if (this.question) return;
		this.fetchData();
	},

	methods: {
		submitAnswer() {
			if (!this.chosenAnswer) {
				alert("Pick one of the options");
			} else {
				this.answerSubmitted = true;
				if (this.chosenAnswer == this.correctAnswer) {
					this.winCount++;
				} else {
					this.loseCount++;
				}
			}
		},
		async fetchData() {
			this.answerSubmitted = false;
			this.chosenAnswer = undefined;
			this.question = undefined;
			try {
				const response = await fetch(
					"https://opentdb.com/api.php?amount=1&category=18",
				);
				if (!response.ok) {
					throw new Error(`Http error. Status: ${response.status}`);
				}
				const data = await response.json();
				this.question = data.results[0].question;
				this.incorrectAnswers = data.results[0].incorrect_answers;
				this.correctAnswer = data.results[0].correct_answer;
			} catch (err) {
				this.error = "Failed to fetch posts";
				console.error(err);
			} finally {
				this.isLoading = false;
			}
		},
	},
};
</script>

<style lang="scss">
#app {
	font-family: Avenir, Helvetica, Arial, sans-serif;
	-webkit-font-smoothing: antialiased;
	-moz-osx-font-smoothing: grayscale;
	text-align: center;
	color: #2c3e50;
	margin: 60px auto;
	max-width: 960px;
}

input[type="radio"] {
	margin: 12px 4px;
}

button.send {
	margin-top: 12px;
	height: 40px;
	min-width: 120px;
	padding: 0 16px;
	color: #fff;
	background-color: #1867c0;
	border: 1px solid #1867c0;
	cursor: pointer;
}
</style>
