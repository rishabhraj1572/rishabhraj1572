# Hi, I’m Rishabh Raj 👋

**Software engineer at Accenture** · Member of [@kubernetes](https://github.com/kubernetes) and [@kubernetes-sigs](https://github.com/kubernetes-sigs)

My background is in AI and data engineering. Outside work, I contribute to Kubernetes and [Kueue](https://github.com/kubernetes-sigs/kueue) in Go. I’m especially interested in how batch jobs share cluster resources.

## Why did Kueue admit a 7-CPU Spark job into a 4-CPU queue?

Kueue counted **3 CPUs** for the driver and two executors. It missed the init containers in their inline Pod templates. With those included, the driver needed 3 CPUs and each executor needed 2, bringing the total to **7 CPUs**.

I [fixed the quota calculation](https://github.com/kubernetes-sigs/kueue/pull/19838) so Kueue counts those init containers before admitting the job.

## More upstream work

- **Kubernetes** · [Fixed a race in eviction handling](https://github.com/kubernetes/kubernetes/pull/144148) that could delete an eviction too early when two requests targeted the same Pod.
- **Kueue** · [Updated the Pod importer](https://github.com/kubernetes-sigs/kueue/pull/19302) to recheck Pod identity and queue assignment before retrying a failed update.
- **Kubernetes docs** · [Showed how to add an image pull secret](https://github.com/kubernetes/website/pull/59942) without losing the ones a ServiceAccount already uses.

[Browse my merged Kubernetes and SIGs pull requests →](https://github.com/search?q=author%3Arishabhraj1572+is%3Apr+is%3Amerged+org%3Akubernetes+org%3Akubernetes-sigs&type=pullrequests)

---

[LinkedIn](https://www.linkedin.com/in/rishabhraj157) · [Email](mailto:rishabhraj1572@gmail.com) · [Telegram](https://t.me/rraj1572) · [Instagram](https://instagram.com/rishabhraj157)
