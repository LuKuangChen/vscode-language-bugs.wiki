Distribution snippets are generated with the following script. The `names` and `notations` are extracted from the OpenBUGS manual using scripts listed in [Appendix](#Appendix).

```JS
{
	let names = [
		"Bernoulli",
		"Binomial",
		"Categorical",
		"Negative Binomial",
		"Poisson",
		"Geometric",
		"Geometric (alternative form)",
		"Non-central Hypergeometric",
		"Beta",
		"Chi-squared",
		"Double Exponential",
		"Exponential",
		"Flat",
		"Gamma",
		"Generalized Extreme Value",
		"Generalized F",
		"Generalized Gamma",
		"Generalized Pareto",
		"Generic LogLikelihood Distribution",
		"Log-normal",
		"Logistic",
		"Normal",
		"Pareto",
		"Student-t",
		"Uniform",
		"Weibull",
		"Multinomial",
		"Dirichlet",
		"Multivariate Normal",
		"Multivariate Student-t",
		"Wishart"
	];
	let notations = [
		"r ~ dbern(p)",
		"r ~ dbin(p, n)",
		"r ~ dcat(p[])",
		"x ~ dnegbin(p, r)",
		"r ~ dpois(lambda)",
		"r ~ dgeom(p)",
		"r ~ dgeom0(p)",
		"x ~ dhyper(n, m, N, psi)",
		"p ~ dbeta(a, b)",
		"x ~ dchisqr(k)",
		"x ~ ddexp(mu, tau)",
		"x ~ dexp(lambda)",
		"x ~ dflat()",
		"x ~ dgamma(r, mu)",
		"x ~ dgev(mu, sigma, eta)",
		"x ~ df(n, m, mu, tau)",
		"x ~ dggamma(r, mu, beta)",
		"x ~ dgpar(mu, sigma, eta)",
		"x ~ dloglik(lambda)",
		"x ~ dlnorm(mu, tau)",
		"x ~ dlogis(mu, tau)",
		"x ~ dnorm(mu, tau)",
		"x ~ dpar(alpha, c)",
		"x ~ dt(mu, tau, k)",
		"x ~ dunif(a, b)",
		"x ~ dweib(v, lambda)",
		"x[] ~ dmulti(p[], N)",
		"p[] ~ ddirich(alpha[])",
		"x[] ~ dmnorm(mu[], T[,])",
		"x[] ~ dmt(mu[], T[,], k)",
		"x[,] ~ dwish(R[,], k)"
	];
	if (names.length !== notations.length) {
		console.log("names and notations have mismatched lengths.")
	} else {
		let snippets = [...names.keys()].
			map(function (i) {
				let name = names[i];
				let notation = notations[i];
				let operator, argsText;
				[operator, argsText] = notation.split(" ~ ")[1].split("(");
				let args = argsText.slice(0, -1).split(", ");
				let snippetArgs = args.
					map(function (arg, i) {
						return "${" + (i + 1) + ":" + arg + "}";
					}).
					join(", ");
				let body = operator + "(" + snippetArgs + ")"
				return [
					name,
					{
						"prefix": notation.split(" ~ ")[1],
						"body": [body]
					}
				];
			})
		console.log(JSON.stringify(Object.fromEntries(snippets), null, "\t"))
	}
}
```

Function snippets are generated with the following script. The `notations` and `descriptions` are extracted from the OpenBUGS manual using scripts listed in [Appendix](#Appendix).

```JS
{
	let notations = [
		"abs(e)",
		"arccos(e)",
		"arccosh(e)",
		"arcsin(e)",
		"arcsinh(e)",
		"arctan(e)",
		"arctanh(e)",
		"cloglog(e)",
		"cos(e)",
		"cosh(e)",
		"cumulative(s1, s2)",
		"cut(e)",
		"density(s1, s2)",
		"deviance(s1, s2)",
		"equals(e1, e2)",
		"exp(e)",
		"gammap(s1, s2)",
		"ilogit(e)",
		"icloglog(e)",
		"integral(F(s), s1, s2, s3)",
		"log(e)",
		"logfact(e)",
		"loggam(e)",
		"logit(e)",
		"max(e1, e2)",
		"min(e1, e2)",
		"phi(e)",
		"post.p.value(s)",
		"pow(e1, e2)",
		"prior.p.value(s)",
		"probit(e)",
		"replicate.post(s)",
		"replicate.prior(s)",
		"round(e)",
		"sin(e)",
		"sinh(e)",
		"solution(F(s), s1, s2, s3)",
		"sqrt(e)",
		"step(e)",
		"tan(e)",
		"tanh(e)",
		"trunc(e)",
		"inprod(v1, v2)",
		"interp.lin(e, v1, v2)",
		"inverse(v)",
		"logdet(v)",
		"mean(v)",
		"eigen.vals(v)",
		"ode(v1, v2, D(v3, s1), s2, s3)",
		"prod(v)",
		"p.valueM(v)",
		"rank(v, s)",
		"ranked(v, s)",
		"replicate.postM(v)",
		"sd(v)",
		"sort(v)",
		"sum(v)"
	];
	let descriptions = [
		"absolute value of e, |e|",
		"inverse cosine of e",
		"inverse hyperbolic cosine of e",
		"inverse sine of e",
		"inverse hyperbolic sine of e",
		"inverse tangent of e",
		"inverse hyperbolic tangent of e",
		"complementary log log of e, ln(- ln(1 - e))",
		"cosine of e",
		"hyperbolic cosine of e",
		"tail area of distribution of s1 up to the value of s2, s1 must be stochastic, s1 and s2 can be the same",
		"cuts edges in the graph.",
		"density of distribution of s1 at value of s2, s1 must be a stochastic node supplied as data, s1 and s2 can be the same.",
		"deviance of distribution of s1 at value of s2, s1 must be a stochastic node supplied as data, s1 and s2 can be the same.",
		"1 if value of e 1 equals value of e 2; 0 otherwise",
		"exp(e)",
		"partial (incomplete) gamma function, value of standard gamma density with parameter s1 integrated up to s2",
		"exp(e) / (1 + exp(e))",
		"1 - exp(- exp(e))",
		"definite integral of function F(s) between s = s1 and s = s2 to accuracy s3",
		"natural logarithm of e",
		"ln(e!)",
		"logarithm of gamma function of e",
		"ln(e / (1 - e))",
		"e1 if e1 > e2; e2 otherwise",
		"e1 if e1 < e2; e2 otherwise",
		"standard normal cdf",
		"s must be a stochastic node, returns one if a sample from the prior is less than the value of s",
		"e1 ^ e2",
		"s must be a stochastic node, returns one if a sample from the prior after resampling its stochastic parents is less than value of s.",
		"inverse of phi(e)",
		"replicate from distribution of s, s must be stochastic node",
		"replicate from distribution of s after replicating from it parents if they are stochastic, s must be stochastic node",
		"nearest integer to e",
		"sine of e",
		"hyperbolic sine of e",
		"a solution of equation F(s) = 0 lying between s = s1 and s = s2 to accuracy s3, s1 and s2 must bracket a solution",
		"e ^ (1 / 2)",
		"1 if e >= 0; 0 otherwise",
		"tangent of e",
		"hyperbolic tangent of e",
		"greatest integer less than or equal to e",
		"inner product of v1 and v2, Σᵢ v1ᵢv2ᵢ",
		"v2ₚ + (v2ₚ₊₁ - v2ₚ) * (e - v1ₚ) / (v1ₚ + 1 - v1ₚ) where the elements of v1 are in ascending order and p is such that v1ₚ < e < v1ₚ₊₁.\nGiven function values in the vector v2 evaluated at the points in v1, this estimates the function value at a new point e by simple linear interpolation using the closest bounding pair of points. For example, given the population in 1991, 2001 and 2011, we might want to estimate the population in 2004.",
		"inverse of symmetric positive-definite matrix v",
		"log of determinant of v for symmetric positive-definite",
		"Σᵢ (vᵢ / n) where n = dim(v)",
		"eigenvalues of matrix v",
		"solution of system of ordinary differential equations at grid of points v2 given initial values v1 at time s2 solved to accuracy s3. v3 is a vector of components of the system of ode and s1 is the time variable.",
		"Πᵢ vᵢ",
		"v must be a multivariate stochastic node, returns a vector of ones and zeros depending on if a sample from the prior is less than value of the corresponding component of v",
		"number of components of v less than or equal to s",
		"the s th smallest component of v",
		"replicate from multivariate distribution of v, v must be stochastic and multivariate",
		"standard deviation of components of v (n - 1 in denominator)",
		"vector v sorted in ascending order",
		"Σᵢ vᵢ"
	]
	let snippets = [...notations.keys()].
		map((i) => {
			let notation = notations[i];
			let description = descriptions[i];
			let name = notation.match(/(.*)\(/)[1];
			let args = notation.match(/\(.*\)/)[0].slice(1, -1).split(", ");
			let stringifyArg = (a, i) => {
				return "${" + (i + 1) + ":" + a + "}";
			}
			return [
				name,
				{
					"prefix": notation,
					"body": name + "(" + args.map(stringifyArg).join(", ") + ")",
					description
				}
			]
		})
	console.log(JSON.stringify(Object.fromEntries(snippets), null, "\t"))
}
```

## Appendix

### Extract descriptions of distributions

The following scripts can extract from the manual most distribution names. Some names are added/edited manually later.

```JS
console.log(JSON.stringify(
	[...document.querySelectorAll("body > a#DiscreteUnivariate ~ font > strong > a")].
		filter(function(element) {
			return element.innerText !== "";
		}).
		map(function(element) {
			return element.innerText;
		}), null, "  "))
```

The following scripts can extract from the manual most distribution notations. Some names are added/edited manually later.

```JS
console.log(JSON.stringify(
	[...document.querySelectorAll("body > a#DiscreteUnivariate ~ font > sup")].
		filter(function(element) {
			let text = element.innerText;
			return text.split("~").length === 2;
		}).
		map(function(element) {
			return element.innerText;
		}).
		map(function(text) {
			return text.slice(0, -1)
		})
		, null, "  "))
```

### Extract descriptions of functions

Extract functions notations. Part 1 of 2.

```JS
{
let data = [...document.querySelectorAll(
	'body>a[href="../Examples/Functionals.html"] ~ font[face="Courier New"]'
	)].
	map((element) => {
		return element.innerText;
	}).
	filter((text) => {
		return new RegExp(".*\\(.*\\)").test(text);
	}).
	map((text) => {
		let re = /(.*\(.*\))/;
		return text.match(re)[0];
	})
console.log(JSON.stringify(data, null, "\t"))
}
```

Extract functions notations. Part 2 of 2.

```JS
{
let data = [...document.querySelectorAll(
	'body>a[href="../Examples/Functionals.html"] ~ a#InterpLinFunction font[face="Courier New"]'
	)].
	map((element) => {
		return element.innerText;
	}).
	filter((text) => {
		return new RegExp(".*\\(.*\\)").test(text);
	}).
	map((text) => {
		let re = /(.*\(.*\))/;
		return text.match(re)[0];
	})
console.log(JSON.stringify(data, null, "\t"))
}
```

Extract functions descriptions. Part 1 of 2.

```JS
{
let data = [...document.querySelectorAll(
	'body>a[href="../Examples/Functionals.html"] ~ font[face="Courier New"]'
	)].
	filter((element) => {
		return new RegExp(".*\\(.*\\)").test(element.innerText);
	}).
	map((element) => {
		return element.nextSibling.innerText;
	}).
	filter((text) => {
		return text !== "";
	}).
	map((text) => {
		return text.replace(/\s+/g, " ")
	}).
	map((text) => {
		let re = /(\S.*\S)/;
		let m = text.match(re);
		if (m === null) {
			console.log(JSON.stringify(["error", text, re, m]))
			return "";
		} else {
			return m[0];
		}
	})
console.log(JSON.stringify(data, null, "\t"))
}
```

Extract functions descriptions. Part 2 of 2.

```JS
{
let data = [...document.querySelectorAll(
	'body>a[href="../Examples/Functionals.html"] ~ a#InterpLinFunction font[face="Courier New"]'
	)].
	filter((element) => {
		return new RegExp(".*\\(.*\\)").test(element.innerText);
	}).
	map((element) => {
		return element.nextSibling.innerText;
	}).
	filter((text) => {
		return text !== "";
	}).
	map((text) => {
		return text.replace(/\s+/g, " ")
	}).
	map((text) => {
		let re = /(\S.*\S)/;
		let m = text.match(re);
		if (m === null) {
			console.log(JSON.stringify(["error", text, re, m]))
			return "";
		} else {
			return m[0];
		}
	})
console.log(JSON.stringify(data, null, "\t"))
}
```
