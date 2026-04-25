As a project grows, it tends to become subdivided into services, modules, or whatever you call the components that match its subdomains \(or *bounded contexts*, if you prefer the \[[DDD](<Books referenced#ddd>)\] convention\)\. Still, there remain system\-wide use cases that require collaboration from many or all of the system’s parts – otherwise the components don’t make a single system\. Let’s see how they can be integrated\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Monolith%20to%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Monolith%20to%20Services.png" alt="A monolithic system is subdivided into several services but it is an open question how the resulting components should be integrated." loading="lazy" width=100%/>
</a>
</div>

As integration is not unique to distributed systems – it is present even in smaller programs that need to make data, functions, and classes work together – we’ll take a look at programming and architectural paradigms next\.

## Contents:

- [Programming and architectural paradigms](<Programming and architectural paradigms>)
- [Orchestration](<Orchestration>)
- [Choreography](<Choreography>)
- [Shared data](<Shared data>)
- [Comparison of communication styles](<Comparison of communication styles>)

| \<\< [Four kinds of software](<Four kinds of software>) | ^ [Foundations of software architecture](<Foundations of software architecture>) ^ | [Programming and architectural paradigms](<Programming and architectural paradigms>) \>\> |
| --- | --- | --- |