+++
title = "Teaching AI Chichewa: how a Language Data Trust unlocked 13,000 hours of audio"
authors = ["Development Data Partnership Team"]
categories = ["Case Study"]
dev_partner = ["World Bank"]
tags = ["Ai"]
date = 2026-12-15T00:00:00Z
+++

Mphatso Moyo runs a small business in Malawi. What she wants is practical: information on fertilizer subsidies and on health services. The easiest way to get it would be a free call from her phone, answered in Chichewa. Today, almost no AI can take that call.

<figure style="text-align: center;">
  <img src="teaching-ai-chichewa-how-a-language-data-trust-unlocked-13000-hours-of-audio_thumbnail.png" alt="Chichewa thumbnail" style="max-width: 100%;">
<figcaption style="text-align: center; font-size: 0.9em; color: #555;"><em>Towera Moyo of the World Bank Group team with her aunt, Mphatso Moyo, a Malawian small business owner.</em>
</figcaption>
</figure>


AI models, even small ones, depend on large amounts of training data. But Mphatso is one of about 4 billion people—nearly half the world and mostly in the Global South—who speak languages for which there isn’t sufficient training data to build high quality models.  Unless we close the language divide, the digital divide will widen.

The mainstream approach to closing this gap has been new field data collection, but this approach has been slow and can be costly—up to USD 150 per hour of new audio data—and difficult to sustain over time.[^1] The World Bank Group has signed a [joint commitment on AI and language](https://www.gatesfoundation.org/our-work/progress/ai-for-good/language-commitment), announced with the Gates Foundation in September 2026. It aims for speakers of under-represented languages to be able to use AI tools in their own language and voice within five years. If we are going to meet this goal, we need a new approach.

We are trying something different. For many of our beneficiaries’ languages, the data to train AI models already exists—it’s just locked in proprietary silos across media houses and government archives. The challenge is how to unlock it at scale.

The World Bank Group's [Development Data Partnership](https://datapartnership.org/) program is piloting the Language Data Trust program, with support from the [Gates Foundation](https://www.gatesfoundation.org/). A trust is designed to unlock proprietary digital language content through a standardized legal, technical, and governance framework. It replaces dozens of bilateral negotiations with a single agreement, and, once it moves to commercial terms, is designed to return revenue to local rights holders.

We are grateful to our government, university, and media house counterparts in Malawi, where we are piloting the model. Spoiler alert—the trust has grown the licensed audio available for Chichewa from tens of hours to more than 13,000. That is about 20 times the per-language average of two of Africa's largest speech efforts, WAXAL and African Next Voices.[^2] [^3]    


## How a Language Data Trust works

Government agencies and media houses hold digitized archives of text and audio. But two things keep that data out of reach:

- **Dozens of separate deals**. A firm or researcher seeking data from many providers has to negotiate content licenses with each one. That is costly, and in smaller economies, the return may not justify the expense.

- **Unprepared data**. Whoever wants the data must retrieve it—sometimes by hand with hard drives—and then pre-process it before it can be useful for AI. This level of effort may be untenable for most.

A trust solves both problems and protects the people who own the content:

- **One agreement instead of dozens**. A provider signs once, and the Trust licenses its content to approved users under a single framework.

- **Data that is ready to use**. The trust retrieves and pre-processes the content, so researchers receive it in a searchable and usable form.

- **Protected content**. The trust employs protocols to protect copyright, such as chunking and shuffling content, metering access through an API, and other measures. 

- **Fair revenue sharing**. In the national model, revenue is designed to be shared fairly between large and small providers, which lets more diverse voices take part.



## The Malawi pilot

Chichewa, known in neighboring countries as Chinyanja or Nyanja, is Malawi’s most widely spoken language. About [three in four adults](https://www.afrobarometer.org/wp-content/uploads/2025/03/MLW.AB_.R10.Summary-of-results_Malawi-Afrobarometer-R10-bh-18march25-DI-21Mar25.pdf) speak it as their main language at home,[^4]  with about 17 million speakers in Malawi alone. Related dialects are spoken in Zambia, Mozambique and Zimbabwe.

Using a standard master data license agreement developed by the World Bank, we’ve signed 17 content-provider agreements. 

To date, we've opened early access to two AI developers, under terms that require any model trained on the corpus to be released openly. A Gates Foundation project to improve Malawi's health hotline service will use the corpus, and we are working with the World Bank's education team on a proposal to support Chichewa-language learning in primary schools through AI applications that work on basic phones.

According to Amelia Taylor, Lecturer at the Malawi University of Business and Applied Sciences, “[T]he Data Trust offers an opportunity to build local capacity, establish good practices and develop a shared infrastructure that benefits content creators while stimulating and supporting responsible NLP innovation in Malawi."

After a June 2026 stakeholder workshop in Lilongwe, the Minister of ICT, Dr. Shadric Namalomba, [called the Chichewa AI project a significant milestone for digital innovation and government modernization](https://thetruthmw.com/2026/07/03/malawi-world-bank-discuss-chichewa-ai-model-to-boost-digital-transformation/).


<figure style="text-align: center;">
  <img src="teaching-ai-chichewa-how-a-language-data-trust-unlocked-13000-hours-of-audio_photo1.png" alt="Chichewa photo1" style="max-width: 100%;">
<figcaption style="text-align: center; font-size: 0.9em; color: #555;"><em>Stakeholder consultation on Trust governance, hosted by the Minister of Defense (acting for the Minister of ICT) and the National Statistical Office Commissioner, with government, civil society, media, academia and international organizations.</em>
</figcaption>
</figure>


_In the news:_

- [World Bank picks Malawi for first local language AI project](https://mwnation.com/world-bank-picks-malawi-for-first-local-language-ai-project/) (Nation)

- [Malawi launches Chichewa AI initiative](https://techafricanews.com/2026/06/24/malawi-launches-chichewa-ai-initiative-to-drive-digital-inclusion-and-innovation/) (TechAfrica News)



## What is available

The Chichewa collection holds about pre-processed text and audio (including 350 hours of transcription), tagged with our custom [tagging application](https://datapartnership.org/low-resource-language-library/docs/10-metadata-tagging.html) and [meta-data schema](https://datapartnership.org/lrl-catalog/#metadata). Examples include:

- Household survey audio, collected with consent and de-identified, from more than 1,600 households across Malawi, representing different dialects and accents.

- The entire digital news archives of Nation Publications and the Times Group, two of the country's largest media houses (~20m tokens)

- The Malawi Institute of Education's Chichewa-language curriculum and textbooks, scanned and processed.

- Radio broadcasts from national and community radio stations, covering a range of topics, including news, social issues, economy, health, agriculture, and education.


Browse the full library in the [Language Data Trust catalog](https://datapartnership.org/lrl-catalog/).

<figure style="text-align: center;">
  <img src="teaching-ai-chichewa-how-a-language-data-trust-unlocked-13000-hours-of-audio_photo2.png" alt="Chichewa photo2" style="max-width: 100%;">
<figcaption style="text-align: center; font-size: 0.9em; color: #555;"><em>National Statistical Office (NSO) transcription trainees with lead trainer Ife Adebara and NSO supervisor Isaac Mwale.</em>
</figcaption>
</figure>


## What the data is for

Speech recognition and language models need many hours of real Chichewa to work well. With this collection, researchers can build systems that understand and respond in Chichewa, including voice assistants that people reach by calling a toll-free number from any basic phone. Examples include learning tools built on the primary school curriculum, information services for small business owners like Mphatso and other callers, and speech recognition that transcribes phone surveys, which can make household data collection faster and cheaper. Because approved researchers release their models openly, others can build on what they create.


## What comes next

This release is the first phase: a non-commercial trust under the Development Data Partnership. Next, we are working toward a locally run trust in Malawi, with commercial terms designed to keep data revenue in the country and reward content owners.

We are also working with local universities and research networks, including the [Kuyesera AI Lab](https://kailab.tech/) at the Malawi University of Business and Applied Sciences (MUBAS) and the [Malawi Research and Education Network (MAREN)](https://maren.ac.mw/) to train high-quality Chichewa models with locally based talent.  In February 2027, the World Bank Group, MAREN, and Kuyesera AI Lab are planning a hackathon to encourage local students and faculty to begin fine-tuning their own models and building their Chichewa applications. Lasting progress depends on skills that stay and grow in Malawi.

With no precedent to follow, we learned by doing. Throughout 2027, we’ll be posting step-by-step what we learned, so that others can build their own language data trusts. 

<figure style="text-align: center;">
  <img src="teaching-ai-chichewa-how-a-language-data-trust-unlocked-13000-hours-of-audio_photo3.png" alt="Chichewa photo3" style="max-width: 100%;">
<figcaption style="text-align: center; font-size: 0.9em; color: #555;"><em>During a training session on data trust infrastructure and data processing, Grace Gausi of the Malawi Research and Education Network demonstrates an application she developed for learning Chichewa and other local languages.</em>
</figcaption>
</figure>


## How to get involved

We invite researchers to build with us, and we invite feedback on the trust model.

Researchers can apply to use this data for non-commercial research through the [Language Data Trust catalog](https://datapartnership.org/lrl-catalog/). In return for access, approved researchers agree to release the models they train under a permissive open-source license, with weights, training code and evaluation materials. The data may not be redistributed or used commercially.

To apply for early access Trust materials, go to our work-in-progress [toolkit for building Language Data Trusts](https://datapartnership.org/low-resource-language-library/). 


## Acknowledgments

**Local Partners**: The project would not be possible without the contributions from and collaboration with our local partners. We especially thank: Solomon Dindi (Malawi Research and Education Network); Harold Msusa, Milca Chimbanga and Constance Chongwe (Ministry of ICT); Hector Kankuwe and Isaac Mwale (National Statistical Office); Amelia Taylor (Malawi University of Business and Applied Sciences). We also thank the MAREN team, the NSO enumerators and transcription trainees, the MUBAS lab members, our media house and government archive counterparts, and the new Malawi Data Trust Board.

**Gates Foundation**: We are especially grateful to Howard Lakougna and Rachel Sibande of the Gates Foundation for their support.

**World Bank Group**: Our team: Holly Krambeck, Keongmin Yoon, Yoonjee Kim, Mert Ozdag, Towera Moyo, Wilbert Vundru, and Demister Misomali. We also thank our consultants, Ife Adebara (University of Alberta) and Evance Mathewe (local media and data consultant).

_Photos: DDP Team._



[^1]: Brian DeRenzi et al., "Synthetic Voice Data for Automatic Speech Recognition in African Languages," arXiv:2507.17578 (preprint, submitted July 23, 2025), [https://arxiv.org/abs/2507.17578](https://arxiv.org/abs/2507.17578).
[^2]: Abdoulaye Diack et al., "WAXAL: A Large-Scale Multilingual African Language Speech Corpus," arXiv:2602.02734 (preprint, submitted February 4, 2026; v4, November 17, 2026), [https://arxiv.org/abs/2602.02734](https://arxiv.org/abs/2602.02734).
[^3]: Lanfrica Labs, "Understanding the African Next Voices Datasets," Lanfrica Insights, March 6, 2026, [https://lanfrica.com/en/blog/understanding-the-african-next-voices-datasets](https://lanfrica.com/en/blog/understanding-the-african-next-voices-datasets).
[^4]: Centre for Social Research, University of Malawi (Joseph J. Chunga and Maxton G. Tsoka), "Summary of Results: Afrobarometer Round 10 Survey in Malawi, 2024" (Afrobarometer, 2025), [https://www.afrobarometer.org/wp-content/uploads/2025/03/MLW.AB_.R10.Summary-of-results_Malawi-Afrobarometer-R10-bh-18march25-DI-21Mar25.pdf](https://www.afrobarometer.org/wp-content/uploads/2025/03/MLW.AB_.R10.Summary-of-results_Malawi-Afrobarometer-R10-bh-18march25-DI-21Mar25.pdf).







