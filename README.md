# Aspect-Based-Sentiment-Analysis-of-Hotel-Room-Reviews
The aspect-based sentiment analysis (ABSA) goes beyond simple positive or negative sentiment to identify specific aspects customers mention, such as room, food, or service, and analyze sentiment for each.

<h4>Aspect Based Sentiment Analysis</h4>
<p>Aspect-Based Sentiment Analysis is a way to understand not just whether someone feels positive or negative about something, but exactly what part or aspect they are talking about. Imagine reading a hotel review where the guest says, "The room was clean and cozy, but the service was slow." Instead of just labeling the whole review as positive or negative, ABSA breaks it down to see that the "room" aspect is positive, while the "service" aspect is negative. This helps businesses know exactly what they are doing well and what needs improvement.</p>

<p>It introduces aspect-based sentiment analysis (ABSA), which goes beyond simple positive or negative sentiment to identify specific aspects customers mention, such as room, food, or service, and analyze sentiment for each.</p>

<h3>Aspect-Based Sentiment Analysis Overview</h3>
<img src="Screenshot 2026-12-19 230429.png" alt="Dashboard" width="700"/><br>
<ul>
  <li>ABSA helps understand why customers feel a certain way by analyzing sentiment at the aspect level within reviews.</li>
<li>It uses both classical rule-based methods and transformer-based deep learning models for fine-grained sentiment detection.</li>
</ul>
<h3>Methods and Models Used</h3>
<ul>
  <li>TextBlob provides polarity scores based on lexical rules, while transformer models like DistilBERT classify sentiment as positive or negative.</li>
<li>The Young-Heng-Deberta-Version-3-Base-ABSA model is used for detailed aspect-level sentiment, detecting mixed sentiments in single sentences.</li>
</ul>
<h3>Enhancements and Applications</h3>
<ul>
  <li>Aspect-Level Sentiment Classification (A-L-S-C) uses context windows around known aspects for simpler implementation.</li>
<li>Named Entity Recognition (NER) with spaCy is integrated to capture sentiments about entities like locations or organizations beyond predefined aspects.</li>
<li>It compares multiple methods side-by-side, showing how ABSA adds depth to sentiment analysis for applications in hospitality, e-commerce, and customer service.</li>
</ul>
