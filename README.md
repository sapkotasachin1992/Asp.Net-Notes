# ASP NET Exam Preparation

**User:** Anonymous  
**Created:** 11/27/2026 9:38:00  
**Updated:** 12/17/2026 9:40:34  
**Exported:** 12/17/2026 9:46:14  
**Link:** [https://chatgpt.com/c/6b08fe9b-98f0-83ee-9d9c-5c0dbe770035](https://chatgpt.com/c/6b08fe9b-98f0-83ee-9d9c-5c0dbe770035)  

## Response:
11/27/2026, 9:39:14 AM · gpt-6

> **Extracting and reviewing reference book PDFs**
>
>
> **Checking PDF OCR readiness and page counts**
>
>
> **Extracting book headings via OCR**
>
>
> **Analyzing OCR Content and Unit Mapping Gaps**
>
>
> **Assessing source coverage**
>
> I’m mapping the available unit materials to the syllabus and past-paper questions, while checking scanned PDFs and OCR quality. I’ll distinguish confirmed content from partial evidence rather than claiming every page was fully analyzed.
>
> **Planning the preparation**
>
> I’m building a four-day schedule that includes revision and past-paper practice daily. I’ll prioritize repeated topics such as security, state management, deployment, Razor, validation, ADO.NET, Docker, and architecture.
>
> **Assessed source coverage and planned preparation**
>
> 
>
> **Analyzed syllabus and OCR-extracted reference books for unit mapping gaps**
>
> 
>
> Worked for 3m 57s

# Net Centric Computing - Complete 4-Day Exam Preparation

(Study materials received) (Analysis phase)

I will use your uploaded syllabus as the primary roadmap, the nine reference-book PDFs as the main teaching resources, and the 2078, 2079, 2081 and 2082 examination papers to determine examination priorities.

One important distinction: your 2078 and 2079 papers are from the older course, the 2081 paper is explicitly labelled **OLD COURSE**, and the 2082 paper is labelled **NEW COURSE**\. Therefore, I will prioritize the new-course syllabus and use older papers mainly to identify overlapping concepts.

## 1\. Course structure and examination weight

Your syllabus contains nine units and allocates 45 teaching hours.

| Unit | Subject | Hours |
|--------|--------|--------|
| 1 | Language Preliminaries | 8 |
| 2 | Introduction to ASP.NET | 3 |
| 3 | HTTP and ASP.NET Core | 3 |
| 4 | Creating ASP.NET Core MVC Applications | 10 |
| 5 | Working with Database | 6 |
| 6 | State Management | 4 |
| 7 | Client-side Development | 4 |
| 8 | Securing ASP.NET Core Applications | 5 |
| 9 | Hosting and Deployment | 2 |
| **Total** | **9 units** | **45** |

**Our main priority\:** Units 1, 4, 5 and 8 deserve substantial preparation because they contain broad theoretical and practical material. However, all nine units will be covered.

## 2\. Textbook-to-syllabus mapping

Your ZIP archive contains **nine separate reference PDFs**, corresponding directly to the nine syllabus units.

(9 of 9 reference chapters identified)

| Syllabus unit | Reference PDF | Main learning areas |
|--------|--------|--------|
| Unit 1 | Unit 1 - Language Preliminaries | C\# fundamentals, OOP, collections, LINQ, exceptions, attributes, async/await |
| Unit 2 | Unit 2 - Introduction to ASP.NET | \.NET, ASP.NET, .NET Core, Mono, CLI, MSIL, CLR |
| Unit 3 | Unit 3 - HTTP and ASP.NET Core | HTTP, request/response, MVC, ASP.NET Core architecture |
| Unit 4 | Unit 4 - Creating ASP.NET Core MVC Applications | Controllers, actions, Razor, views, models, routing, APIs, DI |
| Unit 5 | Unit 5 - Working with Database | ADO.NET, ORM, EF Core, data models, data context, CRUD |
| Unit 6 | Unit 6 - State Management | Session, TempData, HttpContext, cookies, query strings, hidden fields, cache |
| Unit 7 | Unit 7 - Client Side Development | JavaScript, jQuery, forms, validation, Angular, React, SPA |
| Unit 8 | Unit 8 - Securing in ASP.NET Core | Authentication, authorization, Identity, roles, claims, vulnerabilities |
| Unit 9 | Unit 9 - Hosting and Deployment | IIS, Nginx, Apache, Kestrel, hosting models, Docker, Azure |

### Important textbook observations

The reference materials include older ASP.NET Core implementations, particularly\:

- `Startup.cs`
- `ConfigureServices()`
- `Configure()`
- Older hosting configurations
- Older MVC configuration patterns
- Older EF Core and package examples

These are relevant to your examination because your instructor follows the prescribed textbook.

We will follow your requested three-stage teaching method\:

1. Original textbook implementation.
2. Equivalent implementation using your installed .NET SDK.
3. Comparison explaining what changed and what remained conceptually the same.

**Reference-book limitation\:** The nine chapter PDFs are predominantly scanned documents rather than searchable PDFs. Their chapter identities and opening content are identifiable, but some code snippets, diagrams and individual pages require visual inspection before we teach them. I will not invent textbook examples or pretend that unclear OCR text is accurate.

## 3\. Past-year examination analysis

I examined all four uploaded examination papers.

### A. Examination paper overview

| Year | Course code | Course classification |
|--------|--------|--------|
| 2078 | CSC 367 | Earlier syllabus |
| 2079 | CSC 367 | Earlier syllabus |
| 2081 | CSC 360 | Old course |
| 2082 | CSC 378 | New course |

The 2082 examination is particularly important because it explicitly identifies itself as the NEW COURSE.

The 2081 paper focuses heavily on Classic ASP, VBScript, JScript and legacy ASP objects. We will not give these topics the same priority as the current syllabus.

### B. Important recurring topics

These are the topics that deserve extra attention based on actual appearances in the uploaded papers.

(Highest revision priority)

| Topic | Papers containing it |
|--------|--------|
| State management / Session | 2078, 2079, 2082 |
| Docker and containerization | 2078, 2079, 2082 |
| SQL injection | 2078, 2079 |
| HTTP and request/response | 2078, 2079, 2082 |
| Hosting and deployment | 2078, 2079 |
| Lambda expressions | 2079, 2082 |
| ADO.NET | 2079, 2082 |
| jQuery and form validation | 2079, 2082 |
| SPA | 2079, 2082 |
| Roles, claims and policies | 2079, 2082 |
| \.NET architecture and design principles | 2078, 2082 |

Other important topics\:

- Razor syntax and Tag Helpers.
- XSS and output encoding.
- Open Redirect attacks.
- Entity Framework Core.
- Collections and Generics.
- Structs and Enums.
- Exception handling.
- Dependency Injection and IoC.
- Named and positional attribute parameters.
- Data Model and Data Context.
- LINQ.
- Partial classes.
- Asynchronous programming.

These are observed examination patterns, not guarantees of future questions.

### C. Detailed analysis of the 2082 NEW COURSE paper

(Most relevant past paper)

The 2082 paper has two sections.

**Section A - Long Answer Questions**

Attempt any TWO questions, 10 marks each.

| Question | Topics | Marks |
|--------|--------|--------|
| 1 | Lambda expressions, expression vs statement lambda, asynchronous file reading, Async/Await benefits | 10 |
| 2 | Capturing Razor output, dynamically generating HTML using ASP.NET Core and C\# | 10 |
| 3 | ORM, ADO.NET components, retrieving books with price greater than 1000 | 10 |

**Section B - Short Answer Questions**

Attempt any EIGHT questions, 5 marks each.

| Question | Topic |
|--------|--------|
| 4 | Extracting movie name and genre from JSON |
| 5 | \.NET architecture and design principles |
| 6 | Four ways to read HTTP responses in ASP.NET Core |
| 7 | Passing data between pages using Query Strings and Hidden Fields |
| 8 | jQuery client-side form validation |
| 9 | XSS prevention through output encoding |
| 10 | Partial classes and Session State |
| 11 | Traditional Virtual Machine vs Docker Container |
| 12 | SPA and defining an Admin role for CRUD operations |

**My recommendation\:** We should solve the entire 2082 paper during our preparation, not merely read its questions. It gives us a particularly useful guide to the new-course examination style.

### D. Analysis of 2078 and 2079 papers

The older papers provide additional coverage of the syllabus.

| Unit | Important questions found |
|--------|--------|
| 1 | Struct vs Enum, custom exceptions, Collections, Generics, Lambda, LINQ, Delegates and Events, Attributes |
| 2 | \.NET vs ASP.NET, .NET Core architecture, building, running and testing |
| 3 | HTTP request/response, MVC pattern |
| 4 | Web Forms, Razor syntax, Tag Helpers, DI, IoC, URL routing |
| 5 | ADO.NET queries, EF Core insertion, Data Model and Data Context |
| 6 | Cookies, Session, server-side state management, Query Strings |
| 7 | jQuery validation, React, SPA |
| 8 | Authentication, Roles, Claims, Policies, XSS, SQL Injection, Open Redirect |
| 9 | Hosting models, Docker, deployment |

### E. How we will use the old 2081 paper

The 2081 paper contains Classic ASP questions such as\:

- ASP Extensibility.
- Session Object.
- Debugging ASP.
- VBScript vs JScript.
- Application and Server objects.
- Browser Capabilities Component.
- ADO.

We will not spend valuable preparation time learning Classic ASP as if it were part of the current syllabus. Where concepts overlap, such as session management, IIS or ADO, we will explain the current syllabus version.

---

## 4\. Complete four-day study timetable

We have only four days, so I recommend an intensive preparation schedule of approximately 11-13 hours per day, including breaks and revision.

The syllabus hours will guide our allocation, but we will adjust the teaching time according to examination importance and programming difficulty.

**Day 1 - C\# and .NET Foundations** (11 study hours)

UNIT 1 + UNIT 2

1. **Unit 1: Language Preliminaries - 8 hours**
   
   C\# fundamentals, OOP, inheritance, polymorphism, interfaces, delegates, events, collections, generics, LINQ, exceptions, attributes and asynchronous programming.
2. **Unit 2: Introduction to ASP.NET - 3 hours**
   
   \.NET architecture, .NET Core, Mono, ASP.NET frameworks, CLI, MSIL, CLR, build, run, test and deployment.

---

**Daily revision\:** Practice lambda expressions, exception handling, collections, architecture and .NET CLI questions.

---

**Day 2 - HTTP and ASP.NET Core MVC** (10 hours)

UNIT 3 + UNIT 4 (PART 1)

1. **Unit 3: HTTP and ASP.NET Core - 3 hours**
   
   HTTP, request/response messages, MVC, application architecture and ASP.NET Core architecture.
2. **Unit 4: Creating MVC Applications - 7 hours**
   
   Environment setup, project structure, controllers, actions, action results, Razor syntax, views, Tag Helpers and models.

---

**Daily revision\:** Practice MVC architecture diagrams, HTTP message formats, Razor syntax and controller programming.

---

**Day 3 - MVC, Database and State Management** (11 hours)

UNIT 4 (PART 2) + UNIT 5 + UNIT 6 (PART 1)

1. **Unit 4 completion - 3 hours**
   
   Model binding, validation, routing, Web API, JSON, Dependency Injection and IoC.
2. **Unit 5: Working with Database - 6 hours**
   
   ADO.NET, Connection, Command, Reader, Adapter, ORM, EF Core, providers, data models, data context and CRUD.
3. **Unit 6: State Management - 2 hours**
   
   Stateless HTTP, Session State and TempData.

---

**Daily revision\:** Implement database queries, CRUD operations, routing and session examples. Solve relevant 2078, 2079 and 2082 questions.

---

**Day 4 - Client-side, Security and Deployment** (13 hours)

UNIT 6 (PART 2) + UNIT 7 + UNIT 8 + UNIT 9

1. **Unit 6 completion - 2 hours**
   
   HttpContext, cache, cookies, query strings and hidden fields.
2. **Unit 7: Client-side Development - 4 hours**
   
   JavaScript, jQuery, forms, validation, SPA, Angular and React.
3. **Unit 8: Security - 5 hours**
   
   Authentication, ASP.NET Core Identity, authorization, roles, claims, policies, XSS, SQL Injection, CSRF and Open Redirect.
4. **Unit 9: Hosting and Deployment - 2 hours**
   
   IIS, Nginx, Apache, Kestrel, hosting models, Docker, containers and Azure.

---

**Final revision\:** Complete a mock examination, review important programming questions and revise definitions, comparisons and diagrams.

### Daily time-management approach

For each day, we will use this general pattern\:

| Activity | Approximate time |
|--------|--------|
| Theory lessons | 45% |
| Programming tutorials | 25% |
| Examination questions | 15% |
| Revision and recall | 15% |

The timetable is intensive. If a difficult programming topic takes longer, we will reduce time spent on less important explanations rather than skip a syllabus topic.

## 5\. Complete syllabus coverage checklist

This is our master checklist. We will update it throughout the four days.

Initial status: all topics not started.

**Course progress**

# /

Completed topics: %

[Reset checklist]

This checklist contains the individual topics from your syllabus, not just the unit titles. We will only mark a topic completed after adequately covering it.

## 6\. Important programming topics requiring practical implementation

Theory alone will not be sufficient for this course. We will write actual C\# and ASP.NET Core programs.

Here is our practical implementation priority list.

**C\# programming** (High priority)

1. Classes, objects, constructors and properties.
2. Inheritance, method overriding and polymorphism.
3. Abstract classes and interfaces.
4. Structs and Enums.
5. Delegates and Events.
6. Collections and Generics.
7. File reading and writing.
8. LINQ queries.
9. Expression and statement lambdas.
10. Custom exception handling.
11. Attribute implementation.
12. Asynchronous file reading using Async/Await.

---

**ASP.NET Core MVC** (High priority)

1. Create an MVC project using .NET CLI.
2. Create controllers and actions.
3. Return different ActionResult types.
4. Create Razor Views.
5. Pass data from Controller to View.
6. Implement Model Binding and Validation.
7. Configure URL Routing.
8. Create a Web API and return JSON.
9. Implement Dependency Injection.
10. Understand the HTTP request pipeline.

---

**Database programming** (High priority)

1. ADO.NET Connection, Command, Reader and Adapter.
2. Retrieve records using SQL queries.
3. Retrieve books with price greater than 1000.
4. Retrieve movies by genre.
5. Create database models and DbContext.
6. Perform CRUD using EF Core.
7. Demonstrate ORM and EF Core relationships.

---

**State management** (Important)

1. Session State implementation.
2. TempData implementation.
3. HttpContext usage.
4. Cookie implementation.
5. Passing data using Query Strings.
6. Passing data using Hidden Fields.

---

**Client-side programming** (Important)

1. JavaScript fundamentals.
2. jQuery form validation.
3. React form validation.
4. SPA concepts.
5. Angular and React architecture overview.

---

**Security and deployment** (High priority)

1. ASP.NET Core Identity.
2. Authentication and Authorization.
3. Define Admin and User roles.
4. Implement Claims and Policies.
5. Secure controllers using `[Authorize]`\.
6. Demonstrate and prevent SQL Injection.
7. Understand XSS, CSRF and Open Redirect.
8. Docker containerization.
9. Publish an ASP.NET Core application.

## 7\. How we will handle your Arch Linux environment

I will use your existing development setup\:

| Component | Implementation |
|--------|--------|
| Operating system | Arch Linux |
| Editor | VS Code |
| Language | C\# |
| Framework | ASP.NET Core MVC |
| SDK | Your installed .NET SDK |
| Project creation | \.NET CLI |
| Execution | Linux terminal |
| Debugging | VS Code |

For practical lessons, we will use commands such as\:

```bash
dotnet --info
dotnet new console -n CSharpPractice
cd CSharpPractice
code .
dotnet run
```

For MVC\:

```bash
dotnet new mvc -n WebAppMvc
cd WebAppMvc
code .
dotnet run
```

We will check your installed SDK version before selecting package versions or writing framework-specific code.

**Most importantly\:** We will never require Microsoft Visual Studio or Windows-only development instructions.

## 8\. Our examination strategy

Your 2082 paper has a three-hour duration and 60 full marks, with 24 marks required to pass.

We will prepare for both sections.

| Preparation | What you will practice |
|--------|--------|
| 10-mark answers | Detailed theory, architecture, explanations and programs |
| 5-mark answers | Definitions, comparisons, short explanations and code |
| Programming | Complete runnable programs and examination-friendly code |
| Diagrams | MVC architecture, .NET architecture, HTTP pipeline and hosting |
| Comparisons | Structured tables with important differences |

I will also teach you how to structure answers so that you can reproduce them in your university examination without writing unnecessarily long explanations.

## 9\. Final preparation deliverables

Before your examination, we will aim to complete\:

- [ ] Nine units of theory notes.
- [ ] Important definitions and terminology.
- [ ] Important comparison tables.
- [ ] Architecture diagrams and flowcharts.
- [ ] C\# programming question bank.
- [ ] ASP.NET Core programming question bank.
- [ ] ADO.NET and EF Core practical questions.
- [ ] All questions from the 2082 new-course paper.
- [ ] Relevant questions from 2078 and 2079.
- [ ] A full-length 60-mark mock examination.
- [ ] Final condensed revision notes.

---

## 10\. Our study rules

I will follow these rules throughout our preparation\:

1. One topic at a time.
2. Textbook explanation first, modern implementation second.
3. Simple English, but university-level technical detail.
4. Complete runnable code for important programming topics.
5. No skipping syllabus topics.
6. Past-paper questions integrated into relevant lessons.
7. Regular revision and progress tracking.
8. No unsupported predictions about examination questions.

If a topic is absent from the textbook, I will explicitly identify that and distinguish additional explanations from textbook material.

---

# Preparation analysis completed

**9 syllabus units identified**

**9 reference chapters mapped**

**4 examination papers analyzed**

**4-day preparation roadmap prepared**

---

**Our next step**

We are ready to begin Day 1 with Unit 1: Language Preliminaries.

I will start with the .NET Framework, its architecture, and the compilation and execution of .NET applications, following your reference textbook.

**I will wait for your instruction before beginning Day 1.**

## Response:
11/27/2026, 9:46:14 AM · gpt-6

> **Inspecting Loaded Files and ZIP Contents**
>
>
> **OCRing NCC pages 12 through 20**
>
>
> **OCR-scanning pages for compilation topics**
>
>
> **Inspected and OCR-scanned loaded PDFs for compilation topics**
>
> 
>
> Worked for 2m 19s

# Day 1 - Unit 1: Language Preliminaries

(Day 1 started) (Unit 1) (8 syllabus hours)

Today we are studying C\# and .NET foundations. These concepts are important because ASP.NET Core is built on the .NET platform and uses C\# as its primary programming language in our course.

We will follow your Unit 1 reference book, *Language Preliminaries*, beginning with its Chapter Outline and the section **Introduction to .NET Framework** \(reference-book pages 10-12).

## Today's learning sequence

| No. | Topic | Priority |
|--------|--------|--------|
| 1 | Introduction to .NET Framework | High |
| 2 | \.NET Framework Architecture and Components | High |
| 3 | Compilation and Execution of .NET Applications | Very high |
| 4 | Basic C\# Language Constructs | High |
| 5 | OOP concepts in C\# | Very high |
| 6 | Structs, Enums, Abstract Classes and Interfaces | High |
| 7 | Delegates, Events and Partial Classes | High |
| 8 | Collections, Generics, File I/O and LINQ | Very high |
| 9 | Exceptions, Attributes and Async/Await | Very high |

We will take these one by one. Don't worry if you are unfamiliar with some concepts. I will build the foundation first.

---

# Topic 1: Introduction to .NET Framework

## 1.1 What is .NET?

Let's start with a simple question.

**What happens when you write a C\# program?**

For example\:

```csharp
Console.WriteLine("Hello World");
```

You write this instruction, but your computer's processor doesn't directly understand C\#.

The processor understands machine instructions.

So, something must happen between writing C\# code and executing it.

This is where .NET comes in.

**Definition (exam-oriented)\:**

\.NET is a software development platform developed by Microsoft that provides a managed execution environment, libraries, and tools for developing and executing different types of applications.

It supports application development such as\:

- Console applications.
- Desktop applications.
- Web applications.
- Web APIs.
- Cloud-based applications.
- Mobile applications.

Your textbook describes .NET as a software framework designed and developed by Microsoft to build and execute applications written in different programming languages.

## 1.2 Why do we need .NET?

Imagine you want to develop a web application.

Without a development framework, you would need to implement many things yourself\:

- Memory management.
- File handling.
- Database communication.
- Security.
- Network communication.
- Application execution.

This would require considerable effort.

\.NET provides reusable libraries and runtime services to make application development easier.

For example\:

| Requirement | \.NET provides |
|--------|--------|
| Display output | Console libraries |
| Work with files | File I/O libraries |
| Connect to databases | ADO.NET |
| Create web applications | ASP.NET Core |
| Handle exceptions | Exception-handling mechanisms |
| Manage memory | CLR and garbage collection |

**Simple analogy\:**

Think of .NET as a complete workshop.

- C\# is the language you use to describe what you want.
- \.NET libraries are your collection of tools.
- CLR is the environment responsible for executing and managing your program.

## 1.3 Programming languages supported by .NET

One important feature of .NET is that it supports multiple programming languages.

Your reference book mentions languages including\:

- C\#
- VB.NET
- C++/CLI
- F\#

The important idea is that developers can use different .NET-compatible languages while benefiting from the common runtime and class libraries.

For example\:

A developer can write one application component in C\# and another component in VB.NET, provided they are compatible with the .NET platform and its interoperability rules.

This brings us to an important concept: language interoperability.

**Language interoperability\:** The ability of different programming languages to work together within the .NET environment.

## 1.4 Important characteristics of .NET

1. **Language independence\:** Supports multiple programming languages.
2. **Managed execution\:** The runtime manages program execution.
3. **Automatic memory management\:** Garbage collection helps release unused managed memory.
4. **Rich class libraries\:** Provides reusable functionality.
5. **Exception handling\:** Provides a common mechanism for handling runtime errors.
6. **Security\:** Provides mechanisms for safer application execution.
7. **Cross-platform development\:** Modern .NET supports Windows, Linux and macOS.

Note: The last point describes modern .NET. Your textbook's older .NET Framework primarily targets Windows.

# Topic 2: .NET Framework Architecture and Components

Your reference book explains the main components of .NET Framework on page 12.

Let's understand them one by one.

## 2.1 Main components of .NET Framework

The reference book identifies these components\:

1. Common Language Runtime (CLR).
2. Programming Languages and their Compilers.
3. Common Language Interpreter (as named in the textbook).
4. Framework Class Library (FCL).

### A. Common Language Runtime (CLR)

(Very important)

**Definition\:**

Common Language Runtime (CLR) is the basic and virtual machine component of the .NET Framework. It provides the runtime environment responsible for managing the execution of .NET applications.

In simple words\:

CLR is responsible for running and managing your .NET program.

**Responsibilities of CLR\:**

| Responsibility | Explanation |
|--------|--------|
| Memory management | Manages memory used by applications |
| Garbage collection | Automatically reclaims unused managed memory |
| Type safety | Helps ensure that operations use compatible data types |
| Exception handling | Provides a common mechanism for handling exceptions |
| Thread management | Manages application threads |
| Code execution | Executes managed .NET code |

**Example\:**

Consider this C\# program\:

```csharp
int a = 10;
int b = 20;

int sum = a + b;

Console.WriteLine(sum);
```

When this program executes, CLR provides the runtime environment and manages its execution.

You do not have to manually manage every memory allocation and release operation.

### Managed Code vs Unmanaged Code

Your textbook also introduces these two terms.

**Managed Code\:**

Code that executes under the management of the CLR is called managed code.

Example: A normal C\# application targeting .NET.

**Unmanaged Code\:**

Code that does not execute under CLR management is called unmanaged code.

Examples include traditional native C/C++ programs.

| Managed Code | Unmanaged Code |
|--------|--------|
| Executes under CLR management | Executes outside CLR management |
| Runtime manages memory | Memory management is generally handled manually or through native mechanisms |
| Uses .NET runtime services | Does not automatically receive CLR services |
| Example: C\# application | Example: Native C++ application |

### B. Programming Languages and Compilers

\.NET supports multiple programming languages.

For example\:

- C\#
- VB.NET
- F\#

Each language has its own compiler.

For example\:

**Different language compilers**

**C\#**

C\# Compiler

**VB.NET**

VB.NET Compiler

**Common Intermediate Language (CIL)**

Common intermediate code

The important idea is that different programming languages can be compiled into a common intermediate representation.

This helps different .NET languages work together.

### C. Common Language Interpreter

Your reference book calls this component the **Common Language Interpreter**\.

Its diagram on page 12 shows the different language compilers sending their output toward a common execution layer.

For technical accuracy, the modern .NET execution model uses the CLR to execute intermediate language instructions, typically through a Just-In-Time (JIT) compiler that translates them into native machine code.

Do not confuse the textbook's wording with the standard abbreviation CLI, which in .NET terminology means *Common Language Infrastructure*\.

### D. Framework Class Library (FCL)

**Definition\:**

Framework Class Library (FCL) is a collection of reusable object-oriented classes, methods and other libraries that developers can use while developing .NET applications.

Think of FCL as a collection of ready-made tools.

For example, suppose you want to write text into a file.

Without a library, you would need to implement the file operations yourself.

\.NET provides the `File` class.

```csharp
using System.IO;

File.WriteAllText("notes.txt", "Hello from .NET");
```

Here\:

- `System.IO` provides file-handling functionality.
- `File` is a class.
- `WriteAllText()` is a method.

Other examples of .NET libraries include\:

| Namespace | Purpose |
|--------|--------|
| `System` | Basic types and fundamental functionality |
| `System.IO` | File and stream operations |
| `System.Collections.Generic` | Generic collections |
| `System.Linq` | LINQ operations |
| `System.Threading` | Threading functionality |
| `System.Net.Http` | HTTP communication |

Your reference book compares FCL to header files in C/C++ and packages in Java.

---

## 2.2 Complete .NET architecture

Let's combine what we have learned.

## \.NET Framework Architecture

**Application**

Console · Desktop · Web

**Programming Languages**

C\# · VB.NET · F\#

**Language-specific Compilers**

C\# compiler · VB.NET compiler

**Intermediate Language (IL)**

Common intermediate representation

**CLR - Common Language Runtime**

Execution, memory management, garbage collection, security

**Operating System and Hardware**

---

**FCL - Framework Class Library**

Reusable classes and methods available to applications

Simplified conceptual diagram. FCL is available to applications through the .NET libraries; it is not a sequential execution stage.

## 2.3 Compilation and Execution of .NET Applications

(Important examination topic)

Now let's understand how your C\# program actually runs.

There are two major stages\:

1. Compilation.
2. Execution.

### Stage 1: Writing source code

Suppose you create a file named `Program.cs`\.

```csharp
using System;

class Program
{
    static void Main()
    {
        Console.WriteLine("Hello World");
    }
}
```

This is human-readable C\# source code.

### Stage 2: Compilation

The C\# compiler compiles the source code into an intermediate language called CIL (Common Intermediate Language), also known as MSIL in older .NET terminology.

It also produces metadata and packages the compiled output into an assembly.

For example\:

```text
Program.cs
    |
    v
C# Compiler
    |
    v
Intermediate Language (IL)
    |
    v
Program.dll
```

### Stage 3: CLR execution

When the application runs, the CLR loads the compiled assembly.

It provides the runtime services needed for execution.

### Stage 4: JIT Compilation

The Just-In-Time (JIT) compiler translates the intermediate language instructions into native machine instructions when required.

### Stage 5: Execution

The processor executes those native instructions and produces the output.

**Complete compilation and execution flow**

C\# Source Code (`Program.cs`\)

C\# Compiler

IL / MSIL + Metadata

Assembly (`.dll` or `.exe`\)

CLR loads and manages execution

JIT Compiler

Native Machine Code

Program Execution and Output

**Remember this distinction\:**

- C\# compiler: Converts C\# source code into intermediate language.
- CLR: Manages application execution.
- JIT compiler: Converts intermediate language into native machine instructions.

This distinction is particularly important for examination answers.

## 2.4 Practical demonstration on Arch Linux

Let's execute a real C\# program.

**Step 1: Create a project**

```bash
dotnet new console -n HelloDotNet
cd HelloDotNet
code .
```

**Step 2: Open `Program.cs`**

Replace its contents with\:

```csharp
Console.WriteLine("Hello from .NET!");
Console.WriteLine("Learning Net Centric Computing");
```

**Step 3: Build the project**

```bash
dotnet build
```

This compiles the application and checks for compilation errors.

**Step 4: Run the application**

```bash
dotnet run
```

Expected output\:

```text
Hello from .NET!
Learning Net Centric Computing
```

**Step 5: Inspect the generated files**

```bash
ls
ls bin/Debug/
```

You will find compiled application output under the `bin` directory.

The important thing is that `dotnet build` performs compilation, while `dotnet run` builds if necessary and executes the application.

---

## 2.5 .NET Framework vs Modern .NET

One important distinction for your course\:

| \.NET Framework | Modern .NET |
|--------|--------|
| Primarily Windows-based | Cross-platform |
| Older Microsoft framework | Successor platform |
| Common in older ASP.NET applications | Used by modern ASP.NET Core |
| Versions include 4.x | Versions include 6, 7, 8, 9, 10 |
| Windows-oriented development | Windows, Linux and macOS |

Your Arch Linux environment uses modern .NET, not the traditional Windows-only .NET Framework.

We will keep this distinction in mind throughout our practical lessons.

---

# 3\. Examination preparation: Topic 1 and 2

### Important definitions to memorize

1. **\.NET\:** A Microsoft development platform providing runtime services, libraries and tools for building applications.
2. **CLR\:** Common Language Runtime, responsible for managing the execution of .NET applications.
3. **FCL\:** Framework Class Library, a collection of reusable classes and methods.
4. **Managed Code\:** Code that executes under the management of CLR.
5. **Unmanaged Code\:** Code that executes outside CLR management.
6. **MSIL\:** Microsoft Intermediate Language, an intermediate instruction representation produced during compilation.
7. **JIT\:** Just-In-Time compiler, which translates intermediate language instructions into native machine code.

### Potential examination questions

| Question | Marks (suggested) |
|--------|--------|
| What is .NET Framework? Explain its characteristics. | 5 |
| Explain the architecture of .NET Framework with a diagram. | 10 |
| Explain the major components of .NET Framework. | 5 |
| Differentiate between managed and unmanaged code. | 5 |
| Explain compilation and execution of .NET applications. | 5-10 |
| What is CLR? Explain its responsibilities. | 5 |

---

# 4\. Test yourself

Before moving forward, let's check whether you understood today's first concepts.

**Unit 1 - Quick Quiz** (5 questions)

## 5\. Today's progress

(First lesson completed)

| Topic | Status |
|--------|--------|
| Introduction to .NET Framework | Completed |
| Main .NET components | Completed |
| \.NET architecture | Completed |
| Compilation and execution | Completed |
| Practical .NET CLI demonstration | Completed |

**Next lesson\:** Basic C\# Language Constructs.

We will cover variables, data types, constants, operators, conditional statements and loops, following your reference book.

**First, attempt the five quiz questions.** I will use your answers to identify anything we should revise before moving forward.

## Response:
11/27/2026, 1:54:09 PM · gpt-6

> **Searched textbook PDF for the Basic C# Constructs chapter content**
>
> 
>
> **Listing Mounted Data Files**
>
>
> **Inspected mounted files, ZIP contents, PDF sections, OCR pages, and images**
>
> 
>
> Worked for 1m 55s

# Day 1 - Unit 1

# Topic 3: Basic Language Constructs in C\#

(In progress) (Reference textbook: pages 5-9)

We are now following the next section of your actual Unit 1 reference book: **Basic Languages Constructs**\.

The textbook introduces C\# and explains its programming features, basic program structure and first C\# application.

Let's follow that order.

## 3.1 Introduction to C\#

**Definition (examination-oriented)\:**

C\# is a general-purpose, object-oriented programming language developed by Microsoft. It is designed for Common Language Infrastructure (CLI), which allows different high-level programming languages to work on different computer platforms and architectures.

In simple words, C\# is a programming language used to develop software applications using the .NET platform.

### Why is C\# a widely used professional language?

Your textbook identifies the following characteristics\:

1. It is an object-oriented and structured language.
2. It is component-oriented.
3. It is easy to learn and produces efficient programs.
4. It can be compiled on a variety of computer platforms.
5. It is part of the .NET Framework.

### Strong programming features of C\#

Your textbook lists these features on page 6\:

| Feature | Simple explanation |
|--------|--------|
| Boolean Conditions | Supports true/false conditions |
| Automatic Garbage Collection | Automatically manages unused managed memory |
| Standard Library | Provides reusable programming functionality |
| Assembly Versioning | Supports identification and versioning of assemblies |
| Properties and Events | Supports object data access and event handling |
| Delegates and Events Management | Supports method references and event-based programming |
| Easy-to-use Generics | Allows reusable code with different data types |
| Indexers | Allows objects to be accessed using index syntax |
| Conditional Compilation | Allows selective compilation of code |
| Simple Multithreading | Supports concurrent execution |
| LINQ and Lambda Expressions | Supports querying and functional-style operations |
| Integration with Windows | Supports Windows application integration |

**Exam tip\:** If asked to explain the features of C\#, write the feature name followed by one or two explanatory sentences.

---

## 3.2 Basic structure of a C\# program

This is an important concept because you must understand how a C\# application is organized before writing larger programs.

According to your textbook, a C\# program consists of\:

1. Namespace declaration.
2. Class.
3. Class methods.
4. Class attributes.
5. Main method.
6. Statements and expressions.
7. Comments.

Let's understand each one.

### Example: Basic C\# program

Your reference book uses the following traditional structure\:

```csharp
using System;

namespace HelloWorld
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello World!");
        }
    }
}
```

### Understanding the program

**1\. Namespace declaration**

```csharp
using System;
```

The `using` keyword allows us to use types from a namespace without writing their complete namespace-qualified names.

`System` contains important classes such as `Console`\.

**2\. Namespace**

```csharp
namespace HelloWorld
{
}
```

A namespace is a collection of related types, such as classes and interfaces.

It helps organize code and avoid naming conflicts.

**3\. Class declaration**

```csharp
class Program
{
}
```

A class is a blueprint for creating objects.

It can contain data members and methods.

**4\. Main method**

```csharp
static void Main(string[] args)
{
}
```

The `Main()` method is the entry point of a traditional C\# console application.

Let's understand its components\:

| Keyword | Meaning |
|--------|--------|
| `static` | The method belongs to the class rather than an object instance |
| `void` | The method does not return a value |
| `Main` | The entry-point method name |
| `string[] args` | Receives command-line arguments |

**5\. Statement**

```csharp
Console.WriteLine("Hello World!");
```

A statement is an instruction executed by the program.

Here, the statement displays text in the console.

**6\. Comments**

```csharp
// This is a single-line comment
```

Comments explain code to programmers. They are ignored during program execution.

### Structure diagram

## Structure of a C\# Program

**Namespace Declaration**

using System;

**Namespace**

namespace HelloWorld

**Class**

class Program

**Main Method**

static void Main(string$$$$ args)

**Statements and Expressions**

Console.WriteLine("Hello World\!");

Conceptual hierarchy based on the traditional program structure in your textbook.

## 3.3 Writing your first C\# program on Arch Linux

Your textbook demonstrates creating a console application using Visual Studio 2017/2019.

We will follow the same programming structure but use your actual development environment: Arch Linux, VS Code and .NET CLI.

### Step 1: Create a project

Open your terminal\:

```bash
dotnet new console -n BasicCSharp
cd BasicCSharp
code .
```

### Step 2: Understand the project structure

```text
BasicCSharp/
├── BasicCSharp.csproj
├── Program.cs
├── bin/
└── obj/
```

- `Program.cs`\: Contains the C\# source code.
- `.csproj`\: Contains project configuration.
- `bin/`\: Contains compiled output.
- `obj/`\: Contains intermediate build files.

### Step 3: Write the program

Open `Program.cs` and replace its contents\:

```csharp

using System;

namespace HelloWorld
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello World!");

            // Prevent the program from closing immediately
            Console.ReadLine();
        }
    }
}
```

This follows the textbook's traditional structure.

### Step 4: Execute the program

```bash
dotnet run
```

Expected output\:

```text
Hello World!
```

The program waits for you to press Enter because of `Console.ReadLine()`\.

### Step 5: Understand WriteLine() and ReadLine()

These two methods are particularly important.

| WriteLine() | ReadLine() |
|--------|--------|
| Displays output | Reads input |
| Writes text to console | Reads a line from console |
| Moves to the next line after output | Returns entered text as a string |

Example\:

```csharp
Console.WriteLine("Enter your name:");

string name = Console.ReadLine()!;

Console.WriteLine("Welcome " + name);
```

Output\:

```text
Enter your name:
Sachin
Welcome Sachin
```

---

## 3.4 Modern C\# program structure vs textbook structure

There is something important you should understand.

When you create a console application using a modern .NET SDK, the generated `Program.cs` may look like this\:

```csharp
Console.WriteLine("Hello, World!");
```

Where did the namespace, class and Main method go?

This is called **Top-Level Statements**\.

Modern C\# allows you to write executable statements directly without explicitly declaring the traditional `Program` class and `Main()` method.

The compiler generates the necessary entry-point structure.

| Traditional textbook approach | Modern C\# approach |
|--------|--------|
| Explicit namespace | Optional |
| Explicit class | Often omitted |
| Explicit Main method | Compiler generates entry point |
| Statements inside Main | Statements directly in file |
| More explicit structure | Less boilerplate |

(Important for your examination)

Always understand and practice the traditional structure because it is what your textbook teaches. Also recognize modern top-level statements because that is what you may encounter in your installed SDK.

---

## 3.5 Important examination notes

**Definitions to remember\:**

- C\#: General-purpose, object-oriented programming language developed by Microsoft.
- Namespace: A logical collection of related types.
- Class: A blueprint for creating objects.
- Method: A block of code that performs a particular operation.
- Main method: The traditional entry point of a C\# application.
- Statement: An instruction executed by a program.
- Comment: Non-executable text used to explain source code.

**Possible examination questions\:**

1. What is C\#? Explain its features.
2. Explain the basic structure of a C\# program with an example.
3. What is a namespace? Why is it used?
4. Explain the purpose of the Main method.
5. Differentiate between `Console.WriteLine()` and `Console.ReadLine()`\.

---

# 4\. Practice questions

Try these before moving forward.

**Basic C\# Constructs Quiz** (5 marks)

## 5\. Progress update

**Unit 1 - Language Preliminaries** (In progress)

Completed in our lessons

- Introduction to .NET Framework.
- \.NET Framework architecture and components.
- Compilation and execution.
- Introduction to C\#.
- Strong programming features.
- Basic C\# program structure.
- First C\# console application.

---

**Remaining major topics**

- Basic language constructs: variables, data types, operators, conditions and loops.
- Constructors and Properties.
- Arrays and Strings.
- Indexers and inheritance.
- Remaining OOP concepts and other Unit 1 topics.

**Next topic: C\# Basic Language Constructs - Variables, Data Types, Constants and Operators.**

We will cover these with practical programs, examples and examination questions.

## Response:
11/27/2026, 2:25:59 PM · gpt-6

> **Inspecting Exact PDF Pages 19–24**
>
>
> ****
>
> 
>
> **Inspected PDF pages 19–24 from the extracted reference archive**
>
> 
>
> Worked for 1m 12s

# Day 1 - Unit 1: Language Preliminaries

## Topic 4: Data Types, Variables, Constants and Operators in C\#

This topic is important because it forms the foundation of C\# programming. Your reference book covers these concepts on printed pages **10-15**\.

Let's understand each concept with simple examples and then practise them on your Arch Linux system.

---

## 1\. Data Types in C\#

**Definition\:** A data type specifies the type of value that a variable can store, such as an integer, decimal number, character or text.

For example\:

```csharp
int age = 22;
string name = "Sachin";
bool isStudent = true;
```

Here\:

- `int` stores an integer.
- `string` stores text.
- `bool` stores either `true` or `false`\.

Your textbook divides C\# data types into two main categories\:

**C\# Data Types**

**Value Types**

Store their value directly.

Examples: `int`, `float`, `double`, `bool`, `char`, `struct`, `enum`\.

**Reference Types**

Store a reference to an object.

Examples: `class`, `string`, `array`, `interface`, `delegate`\.

### A. Value Types

A value type variable stores its value directly. When you assign one value-type variable to another, the value is copied.

Example\:

```csharp
int a = 10;
int b = a;

b = 20;

Console.WriteLine(a); // 10
Console.WriteLine(b); // 20
```

**Why is `a` still 10?**

Because `b = a` copies the value of `a`\. Changing `b` does not change `a`\.

Your textbook further divides value types into three categories\:

1. Simple types
2. Enumeration types
3. Structure types

The simple types include\:

| Category | C\# data type | Example |
|--------|--------|--------|
| Integer | `int` | `int age = 20;` |
| Integer | `short` | `short x = 10;` |
| Integer | `byte` | `byte x = 100;` |
| Integer | `long` | `long x = 100000;` |
| Floating-point | `float` | `float x = 10.5f;` |
| Floating-point | `double` | `double x = 10.5;` |
| Decimal | `decimal` | `decimal price = 99.99m;` |
| Boolean | `bool` | `bool active = true;` |
| Character | `char` | `char grade = 'A';` |

**Important\:** `float` values usually need an `f` suffix, and `decimal` values need an `m` suffix.

### B. Reference Types

A reference type variable holds a reference to an object rather than storing the entire object directly in the variable.

Example\:

```csharp
class Student
{
    public string Name;
}

Student student1 = new Student();
student1.Name = "Ram";

Student student2 = student1;

student2.Name = "Hari";

Console.WriteLine(student1.Name);
```

Output\:

```text
Hari
```

**Why does it print Hari?**

Because `student1` and `student2` refer to the same object. Changing the object's `Name` through one reference is visible through the other.

Reference types in your textbook include\:

- Class type
- String type
- Delegate type
- Interface type
- Array type

Technical note: The textbook describes value types as being stored on the stack and reference-type objects on the managed heap. This is a useful introductory simplification, but not an absolute rule. Actual storage depends on the context and implementation.

---

## 2\. Variables

**Definition\:** A variable is a named memory location used to store data whose value can change during program execution.

For example\:

```csharp
int age = 20;

age = 25;

Console.WriteLine(age);
```

Output\:

```text
25
```

### Variable declaration syntax

```csharp
data_type variable_name;
```

Example\:

```csharp
int age;
```

### Variable initialization

Initialization means assigning an initial value to a variable.

```csharp
int age = 20;
```

You can also declare multiple variables of the same type in one statement\:

```csharp
int x = 10, y = 20, z = 30;
```

### Important rules for variables

1. A variable must be declared before it is used.
2. A local variable must be initialized before it is read.
3. C\# is case-sensitive. `Age` and `age` are different variables.
4. A variable name cannot contain spaces.
5. A variable name cannot begin with a number.

Example\:

```csharp
int age = 20;
int Age = 30;

Console.WriteLine(age); // 20
Console.WriteLine(Age); // 30
```

### Default values

Your textbook also discusses default values.

For example, default values of common types include\:

| Data type | Default value |
|--------|--------|
| `bool` | `false` |
| Numeric types | `0` |
| Reference types | `null` |

Remember: these defaults apply to fields and automatically initialized storage. A local variable inside a method must be assigned before you use it.

---

## 3\. Constants

**Definition\:** A constant is a variable whose value cannot be changed throughout its lifetime.

In C\#, we use the `const` keyword to declare a constant.

Syntax\:

```csharp
const data_type variable_name = value;
```

Example\:

```csharp
const double PI = 3.14159;

Console.WriteLine(PI);
```

You cannot change its value later\:

```csharp
const int age = 20;

// age = 25; // Error
```

### Characteristics of constants

According to your reference book\:

1. They must be initialized during declaration.
2. Their values remain unchanged throughout the program's lifetime.
3. Constant variables are implicitly static.
4. Constants make programs easier to modify.

**Real-world example\:**

Suppose you are developing a shopping application. You want to define the tax rate.

```csharp
const double TAX_RATE = 0.13;

double price = 1000;
double tax = price * TAX_RATE;

Console.WriteLine(tax);
```

Output\:

```text
130
```

If the tax rate needs to change, you can update it in one place.

Modern C\# note: `const` is for compile-time constants. C\# also has `readonly`, which allows a field to be assigned at declaration or in a constructor.

---

## 4\. Operators in C\#

**Definition\:** An operator is a symbol that tells the compiler to perform a specific mathematical or logical operation.

For example\:

```csharp
int a = 10;
int b = 5;

int result = a + b;
Console.WriteLine(result);
```

Output\:

```text
15
```

Your textbook identifies five major categories of operators\:

1. Arithmetic operators
2. Assignment operators
3. Relational operators
4. Logical operators
5. Bitwise operators

Let's understand them individually.

### A. Arithmetic Operators

Arithmetic operators perform mathematical operations.

| Operator | Meaning | Example | Result |
|--------|--------|--------|--------|
| `+` | Addition | `10 + 5` | 15 |
| `-` | Subtraction | `10 - 5` | 5 |
| `*` | Multiplication | `10 * 5` | 50 |
| `/` | Division | `10 / 5` | 2 |
| `%` | Modulus (remainder) | `10 % 3` | 1 |
| `++` | Increment | `a++` | Increases by 1 |
| `--` | Decrement | `a--` | Decreases by 1 |

Example\:

```csharp
int a = 10;
int b = 3;

Console.WriteLine(a + b);
Console.WriteLine(a - b);
Console.WriteLine(a * b);
Console.WriteLine(a / b);
Console.WriteLine(a % b);
```

Output\:

```text
13
7
30
3
1
```

**Important exam point\:** When both operands are integers, division produces an integer result.

For example\:

```csharp
Console.WriteLine(10 / 3); // 3
Console.WriteLine(10.0 / 3); // 3.333...
```

### B. Assignment Operators

Assignment operators assign values to variables.

| Operator | Example | Equivalent to |
|--------|--------|--------|
| `=` | `a = 10` | Assign 10 to a |
| `+=` | `a += 5` | `a = a + 5` |
| `-=` | `a -= 5` | `a = a - 5` |
| `*=` | `a *= 5` | `a = a * 5` |
| `/=` | `a /= 5` | `a = a / 5` |
| `%=` | `a %= 5` | `a = a % 5` |

Example\:

```csharp
int a = 10;

a += 5;

Console.WriteLine(a);
```

Output\:

```text
15
```

### C. Relational Operators

Relational operators compare two values and return either `true` or `false`\.

| Operator | Meaning | Example |
|--------|--------|--------|
| `==` | Equal to | `a == b` |
| `!=` | Not equal to | `a != b` |
| `>` | Greater than | `a > b` |
| `<` | Less than | `a < b` |
| `>=` | Greater than or equal to | `a >= b` |
| `<=` | Less than or equal to | `a <= b` |

Example\:

```csharp
int age = 20;

Console.WriteLine(age > 18);
Console.WriteLine(age == 20);
Console.WriteLine(age < 18);
```

Output\:

```text
True
True
False
```

### D. Logical Operators

Logical operators perform logical operations on Boolean expressions.

&#124; Operator &#124; Name &#124; Meaning &#124;
&#124;---&#124;---&#124;---&#124;
&#124; `&&` &#124; Logical AND &#124; True if both conditions are true &#124;
&#124; `||` &#124; Logical OR &#124; True if at least one condition is true &#124;
&#124; `!` &#124; Logical NOT &#124; Reverses the Boolean result &#124;

Example\:

```csharp
int age = 22;
bool hasLicense = true;

Console.WriteLine(age >= 18 && hasLicense);
Console.WriteLine(age < 18 || hasLicense);
Console.WriteLine(!hasLicense);
```

Output\:

```text
True
True
False
```

**Real-world example\:**

Imagine a website that allows users to register only if they are at least 18 and have accepted the terms.

```csharp
int age = 20;
bool acceptedTerms = true;

if (age >= 18 && acceptedTerms)
{
    Console.WriteLine("Registration allowed");
}
else
{
    Console.WriteLine("Registration denied");
}
```

### E. Bitwise Operators

Bitwise operators perform operations on individual bits of integer values.

Your textbook explains these operators using binary numbers.

The main bitwise operators are\:

&#124; Operator &#124; Meaning &#124;
&#124;---&#124;---&#124;
&#124; `&` &#124; Bitwise AND &#124;
&#124; `|` &#124; Bitwise OR &#124;
&#124; `^` &#124; Bitwise XOR &#124;
&#124; `~` &#124; Bitwise complement &#124;
&#124; `<<` &#124; Left shift &#124;
&#124; `>>` &#124; Right shift &#124;

Consider\:

```text
A = 60 = 0011 1100
B = 13 = 0000 1101
```

**Bitwise AND (`&`\)**

A bit becomes 1 only when both corresponding bits are 1.

```text
  0011 1100
& 0000 1101
------------
  0000 1100
```

Result = 12.

**Bitwise OR (`|`\)**

A bit becomes 1 when at least one corresponding bit is 1.

```text
  0011 1100
| 0000 1101
------------
  0011 1101
```

Result = 61.

**Bitwise XOR (`^`\)**

A bit becomes 1 when the corresponding bits are different.

```text
  0011 1100
^ 0000 1101
------------
  0011 0001
```

Result = 49.

**Left shift (`<<`\)**

Moves bits to the left.

```csharp
int a = 60;

Console.WriteLine(a << 2);
```

Result\:

```text
240
```

**Right shift (`>>`\)**

Moves bits to the right.

```csharp
int a = 60;

Console.WriteLine(a >> 2);
```

Result\:

```text
15
```

---

## 5\. Operator Precedence

Operator precedence determines the order in which operators are evaluated in an expression.

For example\:

```csharp
int result = 10 + 5 * 2;

Console.WriteLine(result);
```

Output\:

```text
20
```

Why not 30?

Because multiplication has higher precedence than addition.

The calculation is\:

1. `5 * 2 = 10`
2. `10 + 10 = 20`

You can use parentheses to control the order\:

```csharp
int result = (10 + 5) * 2;

Console.WriteLine(result);
```

Output\:

```text
30
```

**Remember\:** Parentheses are evaluated first.

---

## 6\. Practical: Run everything in your C\# project

Let's practise these concepts together.

Open your terminal\:

```bash
cd ~/Desktop/c_sharp
dotnet new console -n Unit1Practice
cd Unit1Practice
code .
```

Replace the contents of `Program.cs` with this\:

```csharp

using System;

class Program
{
    static void Main(string[] args)
    {
        // Variables and data types
        int age = 22;
        string name = "Sachin";
        double marks = 85.5;
        bool isStudent = true;

        Console.WriteLine("Student Information");
        Console.WriteLine("Name: " + name);
        Console.WriteLine("Age: " + age);
        Console.WriteLine("Marks: " + marks);
        Console.WriteLine("Student: " + isStudent);

        // Constant
        const double PI = 3.14159;

        Console.WriteLine("\nConstant PI: " + PI);

        // Arithmetic operators
        int a = 10;
        int b = 3;

        Console.WriteLine("\nArithmetic");
        Console.WriteLine(a + b);
        Console.WriteLine(a - b);
        Console.WriteLine(a * b);
        Console.WriteLine(a / b);
        Console.WriteLine(a % b);

        // Relational operators
        Console.WriteLine("\nRelational");
        Console.WriteLine(a > b);
        Console.WriteLine(a == b);

        // Logical operators
        Console.WriteLine("\nLogical");
        Console.WriteLine(a > 5 && b < 5);
        Console.WriteLine(a < 5 || b < 5);

        // Assignment operator
        a += 5;

        Console.WriteLine("\nAfter assignment: " + a);
    }
}
```

Run it\:

```bash
dotnet run
```

Try changing the values and observing how the output changes.

---

## 7\. Exam preparation: What you should remember

These are especially useful short-answer and long-answer topics from this section.

&#124; Possible exam question &#124; What to prepare &#124;
&#124;---&#124;---&#124;
&#124; Explain data types in C\# &#124; Value types and reference types with examples &#124;
&#124; Differentiate value and reference types &#124; Copying values vs sharing object references &#124;
&#124; Define variables and constants &#124; Definition, syntax and examples &#124;
&#124; Explain operators in C\# &#124; Five categories with examples &#124;
&#124; Differentiate logical and bitwise operators &#124; `&&` vs `&`, `||` vs `|` &#124;
&#124; Explain operator precedence &#124; Evaluation order with examples &#124;

### Important differences

| Value type | Reference type |
|--------|--------|
| Stores a value directly | Holds a reference to an object |
| Assignment copies the value | Assignment copies the reference |
| Examples: `int`, `bool`, `char` | Examples: `class`, `string`, `array` |

| Variable | Constant |
|--------|--------|
| Declared using a data type | Declared using `const` |
| Value can change | Value cannot change |
| Can be initialized later in permitted contexts | Must be initialized at declaration |

---

## 8\. Quick knowledge check

Try these five questions. You can answer in your own words; I'll correct any mistakes.

**Unit 1 - Topic 4 quiz** (/5 answered)

**Next topic\:** Conditional statements (`if`, `if-else`, nested `if`, and `switch`\) and loops in C\#. These are essential for writing actual programs and are also important for your examination.

## Response:
11/28/2026, 8:54:21 AM · gpt-6

> **Listing Source Pages 24–30**
>
>
> ****
>
> 
>
> **Rendered and analyzed PDF pages and extracted Unit 1 materials**
>
> 
>
> Worked for 2m 4s

# Day 1 - Unit 1: Language Preliminaries

## Topic 5: Flow Control - Conditional Statements and Loops in C\#

This is an important programming topic. It teaches you how to make decisions and repeat instructions in a program.

I've followed your reference book's section **“Flow Control of Programming”**, beginning around printed page 16. It covers\:

1. `if/else` construct
2. `switch` construct
3. Loops: `for`, `foreach`, `while`, `do/while`
4. Jump statements: `break`, `continue`, `goto`

Let's understand these one by one.

---

## 1\. What is flow control?

**Definition\:** Flow control determines the order in which statements are executed in a program.

Normally, a program executes statements from top to bottom. But sometimes we need to\:

- Execute code only when a condition is true.
- Choose between multiple alternatives.
- Repeat a block of code several times.
- Stop or skip part of a loop.

For these purposes, C\# provides conditional statements, loops and jump statements.

**Flow control in C\#**

**Conditional statements**

`if`, `if-else`, `else-if`, `switch`

**Looping statements**

`for`, `foreach`, `while`, `do-while`

**Jump statements**

`break`, `continue`, `goto`

---

## 2\. If statement

An `if` statement allows you to execute a statement or block of statements only when a specified condition is true.

**Syntax\:**

```csharp
if (condition)
{
    // Statements
}
```

Example\:

```csharp
int age = 20;

if (age >= 18)
{
    Console.WriteLine("You are eligible to vote.");
}
```

Output\:

```text
You are eligible to vote.
```

**How does it work?**

1. The program checks whether `age >= 18`\.
2. If the condition is true, the code inside the `if` block executes.
3. If the condition is false, the block is skipped.

### Real-world example

Imagine a website that allows access only to users who are logged in.

```csharp
bool isLoggedIn = true;

if (isLoggedIn)
{
    Console.WriteLine("Welcome to your dashboard.");
}
```

---

## 3\. If-else statement

An `if-else` statement allows you to execute one block when a condition is true and another block when it is false.

**Syntax\:**

```csharp
if (condition)
{
    // Executes when true
}
else
{
    // Executes when false
}
```

Example\:

```csharp
int number = 7;

if (number % 2 == 0)
{
    Console.WriteLine("Even number");
}
else
{
    Console.WriteLine("Odd number");
}
```

Output\:

```text
Odd number
```

**Explanation\:** The modulus operator `%` returns the remainder. If a number divided by 2 has remainder 0, it is even; otherwise, it is odd.

### Important point from your textbook

The book explains that curly braces can be omitted when there is only one statement in an `if` or `else` block.

For example\:

```csharp
int data = 10;

if (data != 5)
    Console.WriteLine("Value is not equal");
```

However, I recommend using curly braces consistently because they make programs easier to read and reduce mistakes.

---

## 4\. If-else-if ladder

Sometimes we need to check more than two conditions. We can use an `if-else-if` ladder.

**Syntax\:**

```csharp
if (condition1)
{
    // Code
}
else if (condition2)
{
    // Code
}
else if (condition3)
{
    // Code
}
else
{
    // Default code
}
```

Example: Find the largest of three numbers.

```csharp
int x = 10;
int y = 20;
int z = 22;

if (x >= y && x >= z)
{
    Console.WriteLine("X is largest");
}
else if (y >= x && y >= z)
{
    Console.WriteLine("Y is largest");
}
else
{
    Console.WriteLine("Z is largest");
}
```

Output\:

```text
Z is largest
```

**How does it work?**

- First, it checks whether `x` is the largest.
- If not, it checks whether `y` is the largest.
- If neither is largest, it executes the final `else` block.

Notice that the conditions are checked from top to bottom. Once a matching condition is found, the remaining branches are skipped.

---

## 5\. Switch statement

The `switch` statement is used when we need to select one option from multiple predefined choices.

Your textbook describes it as handling program flow based on predefined sets of conditions.

**Syntax\:**

```csharp
switch (expression)
{
    case value1:
        // Statements
        break;

    case value2:
        // Statements
        break;

    default:
        // Default statements
        break;
}
```

Example\:

```csharp
int day = 2;

switch (day)
{
    case 1:
        Console.WriteLine("Sunday");
        break;

    case 2:
        Console.WriteLine("Monday");
        break;

    case 3:
        Console.WriteLine("Tuesday");
        break;

    default:
        Console.WriteLine("Invalid day");
        break;
}
```

Output\:

```text
Monday
```

### What are `case`, `break` and `default`?

- `case`\: Defines a possible matching value.
- `break`\: Exits the switch statement.
- `default`\: Executes when no case matches.

### Practical example: Simple calculator

This follows the same idea as the calculator example in your reference book.

```csharp

Console.Write("Enter first number: ");
int x = Convert.ToInt32(Console.ReadLine());

Console.Write("Enter second number: ");
int y = Convert.ToInt32(Console.ReadLine());

Console.WriteLine("1. Addition");
Console.WriteLine("2. Subtraction");
Console.WriteLine("3. Multiplication");

Console.Write("Choose operation: ");
int choice = Convert.ToInt32(Console.ReadLine());

switch (choice)
{
    case 1:
        Console.WriteLine("Result: " + (x + y));
        break;

    case 2:
        Console.WriteLine("Result: " + (x - y));
        break;

    case 3:
        Console.WriteLine("Result: " + (x * y));
        break;

    default:
        Console.WriteLine("Invalid choice");
        break;
}
```

**Note\:** `Convert.ToInt32()` converts the input text into an integer. `Console.ReadLine()` reads the input provided by the user.

### If-else vs switch

| If-else | Switch |
|--------|--------|
| Can check complex conditions | Selects among matching case values |
| Supports ranges and logical conditions | Traditionally checks a value against cases |
| Useful for multiple types of conditions | Useful for menus and predefined choices |
| Uses `if`, `else if`, `else` | Uses `switch`, `case`, `default` |

---

## 6\. Loops in C\#

A loop allows us to execute a block of code repeatedly while a condition is satisfied.

For example, suppose you want to print numbers from 1 to 100. Writing 100 separate `Console.WriteLine()` statements would be inefficient.

Instead, use a loop.

Your reference book introduces four loop constructs\:

1. `for` loop
2. `foreach` loop
3. `while` loop
4. `do-while` loop

### A. For loop

A `for` loop is generally used when we know how many times we want to repeat a block of code.

**Syntax\:**

```csharp
for (initialization; condition; iterator)
{
    // Statements
}
```

It has three important parts\:

| Part | Purpose |
|--------|--------|
| Initialization | Sets the starting value |
| Condition | Determines whether the loop continues |
| Iterator | Updates the counter after each iteration |

Example: Print numbers from 1 to 5.

```csharp
for (int i = 1; i <= 5; i++)
{
    Console.WriteLine(i);
}
```

Output\:

```text
1
2
3
4
5
```

**Step-by-step execution\:**

1. Initialize `i = 1`\.
2. Check `i <= 5`\. It is true.
3. Print the value of `i`\.
4. Execute `i++`, increasing it by 1.
5. Repeat until `i <= 5` becomes false.

The loop stops when `i` becomes 6.

### B. Nested for loop

A nested loop means placing one loop inside another loop.

Example\:

```csharp
for (int i = 1; i <= 3; i++)
{
    for (int j = 1; j <= 3; j++)
    {
        Console.Write("* ");
    }

    Console.WriteLine();
}
```

Output\:

```text
* * *
* * *
* * *
```

The inner loop completes all its iterations for every single iteration of the outer loop.

Nested loops are commonly used for\:

- Pattern printing.
- Matrix operations.
- Working with rows and columns.
- Comparing elements.

### C. Foreach loop

A `foreach` loop is used to iterate through each element of a collection, such as an array, without manually managing an index.

Your textbook demonstrates it using an array of country names.

Example\:

```csharp
string[] countries =
{
    "Nepal",
    "USA",
    "India",
    "China"
};

foreach (string country in countries)
{
    Console.WriteLine(country);
}
```

Output\:

```text
Nepal
USA
India
China
```

**How does it work?**

1. The loop accesses the first array element.
2. It assigns that element to `country`\.
3. It executes the loop body.
4. It moves to the next element.
5. It stops when all elements have been processed.

You do not need to manually write `i++` or check the array length.

### D. While loop

A `while` loop repeatedly executes a block of code as long as its condition remains true.

It is particularly useful when the number of repetitions is not known in advance.

**Syntax\:**

```csharp
while (condition)
{
    // Statements
}
```

Example\:

```csharp
int i = 1;

while (i <= 5)
{
    Console.WriteLine(i);

    i++;
}
```

Output\:

```text
1
2
3
4
5
```

**Important\:** The condition is checked before executing the loop body.

If the condition is false initially, the loop body will not execute even once.

### E. Do-while loop

A `do-while` loop is similar to a `while` loop, but it checks the condition after executing the loop body.

**Syntax\:**

```csharp
do
{
    // Statements
}
while (condition);
```

Example\:

```csharp
int i = 1;

do
{
    Console.WriteLine(i);

    i++;
}
while (i <= 5);
```

Output\:

```text
1
2
3
4
5
```

**Why is it different from while?**

Consider this example\:

```csharp
int i = 10;

while (i < 5)
{
    Console.WriteLine("While loop");
}
```

Output: Nothing, because the condition is initially false.

Now\:

```csharp
int i = 10;

do
{
    Console.WriteLine("Do-while loop");
}
while (i < 5);
```

Output\:

```text
Do-while loop
```

The body executes once before the condition is checked.

**Comparison of the four loops**

| Loop | Main purpose | Minimum executions |
|--------|--------|--------|
| `for` | Known repetitions | 0 |
| `foreach` | Visit every collection element | 0 |
| `while` | Repeat while condition is true | 0 |
| `do-while` | Execute at least once | 1 |

(Exam important)

The key difference between `while` and `do-while` is when the condition is checked.

---

## 7\. Jump statements

Jump statements change the normal flow of program execution.

Your textbook introduces three jump statements\:

- `break`
- `continue`
- `goto`

### A. Break statement

The `break` statement immediately terminates the current loop or exits a `switch` statement.

Example\:

```csharp
for (int i = 1; i <= 10; i++)
{
    if (i == 5)
    {
        break;
    }

    Console.WriteLine(i);
}
```

Output\:

```text
1
2
3
4
```

When `i` becomes 5, `break` terminates the loop.

### B. Continue statement

The `continue` statement skips the remaining statements in the current iteration and moves to the next iteration.

Example\:

```csharp
for (int i = 1; i <= 5; i++)
{
    if (i == 3)
    {
        continue;
    }

    Console.WriteLine(i);
}
```

Output\:

```text
1
2
4
5
```

When `i` becomes 3, the `Console.WriteLine()` statement is skipped. The loop continues with the next iteration.

### C. Goto statement

The `goto` statement transfers program execution directly to a labelled statement.

Example\:

```csharp
int i = 1;

start:

Console.WriteLine(i);

i++;

if (i <= 5)
{
    goto start;
}
```

Output\:

```text
1
2
3
4
5
```

Here, `start` is a label. The `goto start` statement jumps back to that label.

**Important\:** Your textbook includes `goto` as a jump statement. Learn its syntax for the exam, but in modern application development, prefer structured loops and conditions because they are easier to understand and maintain.

---

## 8\. Difference between break and continue

This is a common examination question.

| Break | Continue |
|--------|--------|
| Terminates the entire current loop | Skips only the current iteration |
| Control moves outside the loop | Control moves to the next iteration |
| Used to stop repetition | Used to skip selected repetitions |

Remember this simple example\:

- `break` \= Stop the loop.
- `continue` \= Skip this turn and continue.

---

## 9\. Practical exercise: Student marks calculator

Let's combine `if-else`, `switch` and loops in one program.

```csharp

Console.Write("Enter student marks: ");

int marks = Convert.ToInt32(Console.ReadLine());

if (marks >= 80 && marks <= 100)
{
    Console.WriteLine("Grade: A");
}
else if (marks >= 60 && marks < 80)
{
    Console.WriteLine("Grade: B");
}
else if (marks >= 40 && marks < 60)
{
    Console.WriteLine("Grade: C");
}
else if (marks >= 0 && marks < 40)
{
    Console.WriteLine("Grade: Fail");
}
else
{
    Console.WriteLine("Invalid marks");
}

// Print numbers from 1 to 5
Console.WriteLine("\nNumbers:");

for (int i = 1; i <= 5; i++)
{
    Console.WriteLine(i);
}
```

Try these changes yourself\:

1. Add grade `A+` for marks of 90 or above.
2. Print only even numbers from 1 to 20.
3. Use a `while` loop instead of the `for` loop.
4. Use a `switch` statement to create a simple menu.

## 10\. Examination preparation

Here are the questions I recommend preparing from this section.

| Likely question | What to include |
|--------|--------|
| What is flow control? | Definition and types |
| Explain if-else with syntax and example. | Conditional execution |
| Explain switch statement. | `case`, `break`, `default` |
| Explain different loops in C\#. | Four loops with syntax and examples |
| Differentiate while and do-while. | Entry-controlled vs exit-controlled |
| Differentiate break and continue. | Terminating vs skipping iteration |
| What is a nested loop? | Loop inside another loop |
| Explain goto statement. | Label and transfer of control |

### Quick quiz

**Flow control quiz** (/5 answered)

---

## What we have completed in Unit 1

- \.NET Framework and modern .NET introduction
- CLR, FCL, IL and JIT compilation
- C\# introduction and program structure
- Data types, variables and constants
- Operators and operator precedence
- Conditional statements and loops

**Next: Access Modifiers and Object-Oriented Programming in C\#** - `public`, `private`, `protected`, `internal`, classes, objects, constructors and the four OOP principles. These concepts are particularly useful when we move into ASP.NET Core MVC.

## Response:
11/28/2026, 8:58:17 AM · gpt-6

> **Locating source files and PDFs**
>
>
> ****
>
> 
>
> **Located source PDFs, listed metadata, and analyzed rendered pages**
>
> 
>
> Worked for 46s

# Day 1 - Unit 1: Language Preliminaries

## Topic 6: Access Modifiers and Methods in C\#

We are now moving to the next section of your reference book, after Flow Control.

This section introduces two important concepts\:

1. Access Modifiers and Access Levels
2. Methods - method signatures, declaration and invocation

These concepts are important because ASP.NET Core applications use classes and methods everywhere.

---

# Part 1: Access Modifiers and Access Levels

## 1\. What are access modifiers?

**Definition\:** Access modifiers are keywords used to specify the accessibility of classes and their members, such as fields, methods and properties.

In simple words, access modifiers determine **who can access a particular class member**\.

For example, imagine you have a bank account\:

- Anyone might be allowed to see a bank's public information.
- Only the account owner should be able to access certain private information.
- A derived class might need access to protected members.

C\# provides access modifiers to control this.

## 2\. Types of access modifiers

Your reference book lists the following access modifiers\:

| Modifier | Meaning |
|--------|--------|
| `public` | Accessible from any code that can access the containing type |
| `private` | Accessible only within the containing class or type |
| `protected` | Accessible within the same class and its derived classes |
| `internal` | Accessible within the same assembly |
| `protected internal` | Accessible within the same assembly OR from derived classes in another assembly |
| `private protected` | Accessible within the containing class and derived classes within the same assembly |

Let's understand the important ones with code.

### A. Public

A `public` member can be accessed from other classes, provided the containing type itself is accessible.

```csharp
class Student
{
    public string name = "Ram";
}

class Program
{
    static void Main()
    {
        Student s = new Student();

        Console.WriteLine(s.name);
    }
}
```

Output\:

```text
Ram
```

The `name` field is public, so another class can access it.

### B. Private

A `private` member can only be accessed within the class where it is declared.

```csharp
class Student
{
    private int age = 20;

    public void Display()
    {
        Console.WriteLine(age);
    }
}

class Program
{
    static void Main()
    {
        Student s = new Student();

        s.Display();

        // s.age = 25; // Error: age is private
    }
}
```

Output\:

```text
20
```

Notice that `Display()` can access `age` because both belong to the same class.

But `Program` cannot directly access `age`\.

### C. Protected

A `protected` member can be accessed within its own class and its derived classes.

First, understand inheritance\:

Inheritance allows one class to acquire the accessible members of another class.

Example\:

```csharp
class Animal
{
    protected string name = "Dog";
}

class Dog : Animal
{
    public void Display()
    {
        Console.WriteLine(name);
    }
}
```

Here\:

- `Animal` is the base class.
- `Dog` is the derived class.
- `Dog` can access the protected `name` member.

### D. Internal

An `internal` member can be accessed by any code within the same assembly.

An assembly is a compiled .NET unit, commonly a `.dll` or `.exe`\.

Example\:

```csharp
class Student
{
    internal int rollNumber = 101;
}

class Program
{
    static void Main()
    {
        Student s = new Student();

        Console.WriteLine(s.rollNumber);
    }
}
```

This works because both classes are in the same assembly.

### E. Protected internal

This combines `protected` and `internal`\.

A member is accessible when either\:

- The code is in the same assembly, or
- The code is in a derived class, even in another assembly.

### F. Private protected

This combines `private` and `protected`\.

A member is accessible\:

- Within its own class.
- Within a derived class that belongs to the same assembly.

Modern C\# clarification: The exact accessibility rules depend on whether the member is a class, struct, top-level type or nested type. The descriptions above focus on class members.

## 3\. Comparison of access modifiers

| Modifier | Same class | Derived class | Same assembly | Other assembly |
|--------|--------|--------|--------|--------|
| `public` | Yes | Yes | Yes | Yes, if type is accessible |
| `private` | Yes | No\* | No\* | No |
| `protected` | Yes | Yes | Not automatically for unrelated classes | Derived classes only |
| `internal` | Yes | Yes | Yes | No |
| `protected internal` | Yes | Yes | Yes | Derived classes |
| `private protected` | Yes | Same assembly only | Only through allowed class hierarchy | No |

\*Private members can be accessed by certain nested types within their containing type; this table describes ordinary class-to-class access.

(Exam important)

Prepare the definition and differences between `public`, `private`, `protected` and `internal`\. Also learn the two combined modifiers because your reference book includes them.

---

# Part 2: Methods in C\#

## 4\. What is a method?

**Definition\:** A method is a block of code that contains a series of statements and performs a particular task when it is called.

In simple words, a method is a reusable block of code.

For example, imagine you are creating a student management application. You might need to\:

- Display student information.
- Calculate total marks.
- Calculate percentage.
- Check whether a student passed.

Instead of writing the same code repeatedly, you can create separate methods.

Example\:

```csharp
class Program
{
    static void Greet()
    {
        Console.WriteLine("Welcome to C#");
    }

    static void Main()
    {
        Greet();
        Greet();
    }
}
```

Output\:

```text
Welcome to C#
Welcome to C#
```

Here, `Greet()` is a method. Calling it twice executes its code twice.

## 5\. Method signature

Your reference book explains that a method is declared by specifying several parts.

A method signature/declaration includes\:

1. Access level - such as `public` or `private`\.
2. Optional modifiers - such as `static`, `abstract` or `sealed`\.
3. Return type - such as `int`, `string` or `void`\.
4. Method name.
5. Parameter list.

Example\:

```csharp
public static int Add(int x, int y)
{
    return x + y;
}
```

Let's break it down\:

## Method declaration

```csharp

public static int Add(int x, int y)
{
    return x + y;
}
```

| Part | Code | Purpose |
|--------|--------|--------|
| Access modifier | `public` | Defines accessibility |
| Modifier | `static` | Belongs to the type |
| Return type | `int` | Returns an integer |
| Method name | `Add` | Identifies the method |
| Parameters | `int x, int y` | Receives two integers |
| Body | `return x + y;` | Performs the task |

**Important distinction\:** In C\#, a method signature technically consists of the method name and parameter types (including parameter modifiers where relevant). Return type and access modifier are parts of the declaration, but not part of the signature used for method overloading.

## 6\. Method declaration

Method declaration means defining a method, including its name, return type, parameters and body.

**General syntax\:**

```csharp
access_modifier return_type method_name(parameters)
{
    // Method body
}
```

Example\:

```csharp
public int Square(int number)
{
    return number * number;
}
```

Here\:

- `public` defines access.
- `int` is the return type.
- `Square` is the method name.
- `int number` is the parameter.
- `return number * number` returns the calculated result.

## 7\. Types of methods based on return values

### A. Method with no return value

A method with return type `void` does not return a value.

```csharp
static void Display()
{
    Console.WriteLine("Hello World");
}
```

Calling it\:

```csharp
Display();
```

### B. Method with a return value

A method can calculate and return a value using the `return` keyword.

```csharp
static int Add(int a, int b)
{
    return a + b;
}
```

Calling it\:

```csharp
int result = Add(10, 20);

Console.WriteLine(result);
```

Output\:

```text
30
```

### C. Method with parameters

Parameters allow a method to receive information from the calling code.

```csharp
static void Welcome(string name)
{
    Console.WriteLine("Welcome " + name);
}
```

Calling\:

```csharp
Welcome("Sachin");
```

Output\:

```text
Welcome Sachin
```

### D. Method without parameters

A method can also work without receiving any parameters.

```csharp
static void ShowMessage()
{
    Console.WriteLine("Learning C#");
}
```

Calling\:

```csharp
ShowMessage();
```

---

## 8\. Method invocation

Method invocation simply means calling or executing a method.

Your textbook explains two types of methods based on how they are invoked\:

1. Instance methods
2. Static methods

### A. Static method

A static method belongs to the class itself rather than an individual object.

You can call it using the class name, or directly from another static method within the same class.

Example\:

```csharp
class Calculator
{
    public static int Add(int a, int b)
    {
        return a + b;
    }
}

class Program
{
    static void Main()
    {
        int result = Calculator.Add(10, 20);

        Console.WriteLine(result);
    }
}
```

Output\:

```text
30
```

Notice\:

```csharp
Calculator.Add(10, 20);
```

We use the class name. We do not need to create a `Calculator` object.

### B. Instance method

An instance method belongs to an object of a class.

To invoke it, we first create an object.

Example\:

```csharp
class Calculator
{
    public int Multiply(int a, int b)
    {
        return a * b;
    }
}

class Program
{
    static void Main()
    {
        Calculator calc = new Calculator();

        int result = calc.Multiply(10, 20);

        Console.WriteLine(result);
    }
}
```

Output\:

```text
200
```

Notice\:

```csharp
Calculator calc = new Calculator();
calc.Multiply(10, 20);
```

First, we create an object. Then we call the instance method using that object.

### Static vs instance methods

| Static method | Instance method |
|--------|--------|
| Belongs to the class/type | Belongs to an object |
| Can be called using the class name | Requires an object to invoke |
| Cannot directly access instance members without an object | Can access instance members |
| Example: `Math.Sqrt(25)` | Example: `student.Display()` |

(Very important)

Your reference book specifically discusses the difference between static and instance methods. Prepare this comparison for the exam.

---

## 9\. Method overloading

Method overloading means defining multiple methods with the same name but different parameter lists.

Example\:

```csharp
class Calculator
{
    public int Add(int a, int b)
    {
        return a + b;
    }

    public int Add(int a, int b, int c)
    {
        return a + b + c;
    }

    public double Add(double a, double b)
    {
        return a + b;
    }
}

class Program
{
    static void Main()
    {
        Calculator calc = new Calculator();

        Console.WriteLine(calc.Add(10, 20));
        Console.WriteLine(calc.Add(10, 20, 30));
        Console.WriteLine(calc.Add(10.5, 20.5));
    }
}
```

Output\:

```text
30
60
31
```

The compiler selects the correct method based on the arguments.

**Important\:** Changing only the return type does not create a valid overload. The parameter list must differ.

---

## 10\. Practical: Build a small student application

Let's combine access modifiers, methods, parameters, return values, static methods and instance methods.

Create a project\:

```bash
cd ~/Desktop/c_sharp
dotnet new console -n MethodsPractice
cd MethodsPractice
code .
```

Replace `Program.cs` with\:

```csharp

using System;

class Student
{
    // Private field
    private string name;

    // Public constructor
    public Student(string studentName)
    {
        name = studentName;
    }

    // Instance method
    public void DisplayName()
    {
        Console.WriteLine("Student: " + name);
    }

    // Instance method with return value
    public int CalculateTotal(int math, int science)
    {
        return math + science;
    }

    // Static method
    public static void ShowCollege()
    {
        Console.WriteLine("College: Tribhuvan University");
    }
}

class Program
{
    static void Main()
    {
        Student student = new Student("Ram");

        student.DisplayName();

        int total = student.CalculateTotal(80, 90);

        Console.WriteLine("Total Marks: " + total);

        Student.ShowCollege();
    }
}
```

Run\:

```bash
dotnet run
```

Expected output\:

```text
Student: Ram
Total Marks: 170
College: Tribhuvan University
```

What did you learn here?

- `private string name` - private data.
- `public Student(...)` - constructor.
- `DisplayName()` - instance method.
- `CalculateTotal()` - instance method with a return value.
- `ShowCollege()` - static method.
- `new Student("Ram")` - object creation.

We will study constructors and OOP in more depth in the next part of Unit 1.

---

## 11\. Examination preparation

| Possible exam question | Preparation |
|--------|--------|
| What are access modifiers? Explain their types. | Definitions and examples |
| Differentiate public and private. | Accessibility |
| Explain protected and internal. | Inheritance and assembly |
| What is a method? Explain its syntax. | Method declaration |
| Explain method invocation. | Calling a method |
| Differentiate static and instance methods. | Class vs object |
| What is method overloading? | Same name, different parameters |

## 12\. Quick quiz

**Access modifiers and methods quiz** (/5 answered)

---

## Unit 1 progress

We have now covered\:

- \.NET architecture and compilation
- C\# program structure
- Data types, variables, constants and operators
- Conditional statements and loops
- Access modifiers and methods

**Next topic: Classes, Objects, Constructors and the four pillars of Object-Oriented Programming (OOP).** This will connect the C\# fundamentals to how real ASP.NET Core applications are structured.

## Response:
11/28/2026, 11:06:48 AM · gpt-6

> **Inspecting PDF Pages and Files**
>
>
> ****
>
> 
>
> **Inspected PDF pages and files**
>
> 
>
> **Searched Unit 1 materials, reference files, and materialized PDFs**
>
> 
>
> **Listing scanned PDF archive contents**
>
>
> **Inspected Unit 1 PDF pages 33–40 via rendered contact sheet images**
>
> 
>
> Worked for 1m 45s

# Day 1 - Unit 1: Language Preliminaries

## Topic 7: Method Overloading, Arrays and Strings in C\#

I checked the next pages of your actual reference book. The next topics are\:

1. Method Overloading
2. Arrays and Strings
3. Declaring and Initializing Arrays of Strings
4. Accessing Array Elements
5. Multidimensional Arrays

These are covered around printed pages 28-31 of Unit 1.

We'll follow that order. The classes, objects and OOP concepts will be covered separately when we reach their relevant sections.

---

# Part 1: Method Overloading

## 1\. What is method overloading?

**Definition\:** Method overloading means defining two or more methods with the same name but different parameter lists.

In simple words, we can create multiple methods with the same name, but each method performs its task using different arguments.

Your textbook explains that method overloading can be performed by changing\:

- The number of arguments.
- The data types of arguments.

### Example

Imagine you want to multiply numbers.

You might need to multiply\:

- Two numbers.
- Three numbers.
- Four numbers.

Instead of creating three different method names, we can use the same method name: `Multiply()`\.

```csharp
using System;

class Calculator
{
    // Method with two parameters
    public static int Multiply(int a, int b)
    {
        return a * b;
    }

    // Method with three parameters
    public static int Multiply(int a, int b, int c)
    {
        return a * b * c;
    }

    // Method with four parameters
    public static int Multiply(int a, int b, int c, int d)
    {
        return a * b * c * d;
    }
}

class Program
{
    static void Main()
    {
        Console.WriteLine(Calculator.Multiply(10, 15));

        Console.WriteLine(Calculator.Multiply(8, 13, 20));

        Console.WriteLine(Calculator.Multiply(3, 7, 10, 7));
    }
}
```

Output\:

```text
150
2080
1470
```

### How does the compiler select the correct method?

Look at these calls\:

```csharp
Calculator.Multiply(10, 15);
Calculator.Multiply(8, 13, 20);
Calculator.Multiply(3, 7, 10, 7);
```

The compiler examines the arguments and selects the matching method.

**Method overloading execution**

`Multiply(10, 15)`

`Multiply(int, int)`

---

`Multiply(8, 13, 20)`

`Multiply(int, int, int)`

---

`Multiply(3, 7, 10, 7)`

`Multiply(int, int, int, int)`

### Method overloading using different data types

Methods can also be overloaded by changing the parameter types.

```csharp
class Calculator
{
    public static int Add(int a, int b)
    {
        return a + b;
    }

    public static double Add(double a, double b)
    {
        return a + b;
    }
}
```

Calling\:

```csharp
Console.WriteLine(Calculator.Add(10, 20));
Console.WriteLine(Calculator.Add(10.5, 20.5));
```

Output\:

```text
30
31
```

### Important rules

1. Overloaded methods have the same name.
2. Their parameter lists must be different.
3. They can differ in the number of parameters.
4. They can differ in parameter data types.
5. Changing only the return type is not sufficient to overload a method.

### Advantages of method overloading

- Improves code readability.
- Allows the same operation to work with different inputs.
- Reduces the need for multiple method names.
- Makes programs easier to maintain.

**Exam-ready answer\:** Method overloading is a feature of C\# that allows multiple methods to have the same name but different parameter lists. It is achieved by changing the number or data types of parameters. The compiler determines which method to execute based on the arguments supplied.

---

# Part 2: Arrays and Strings

## 2\. What is an array?

**Definition\:** An array is a collection of elements of the same data type stored under a single variable name.

Suppose you want to store the marks of five students.

Without an array, you might write\:

```csharp
int mark1 = 80;
int mark2 = 75;
int mark3 = 90;
int mark4 = 65;
int mark5 = 85;
```

This becomes difficult when you have hundreds of students.

Instead, you can use an array\:

```csharp
int[] marks = { 80, 75, 90, 65, 85 };
```

Now all five values are stored under one variable name: `marks`\.

### Why do we need arrays?

- To store multiple values of the same type.
- To reduce the number of individual variables.
- To access values using indexes.
- To process collections of data using loops.

## 3\. Declaring an array

Your reference book shows two ways to declare an array.

**Syntax 1\:**

```csharp
data_type[] array_name;
```

Example\:

```csharp
int[] numbers;
```

**Syntax 2\:**

```csharp
data_type array_name[];
```

This second form is also accepted by C\#, but the first form is the standard C\# convention and is recommended.

Example\:

```csharp
int[] numbers;
string[] names;
double[] prices;
```

## 4\. Initializing an array

Initialization means assigning values to an array.

There are several ways to do this.

### A. Declaration and initialization together

```csharp
int[] numbers = { 10, 20, 30, 40, 50 };
```

### B. Using the `new` keyword with size

```csharp
int[] numbers = new int[5];
```

This creates an integer array containing five elements.

You can assign values individually\:

```csharp
numbers[0] = 10;
numbers[1] = 20;
numbers[2] = 30;
numbers[3] = 40;
numbers[4] = 50;
```

### C. Using `new` with an initializer

```csharp
int[] numbers = new int[]
{
    10, 20, 30, 40, 50
};
```

You can also specify the size\:

```csharp
int[] numbers = new int[5]
{
    10, 20, 30, 40, 50
};
```

**Important textbook point\:** If you initialize an array after declaring it, you must use `new` or assign another existing array.

For example\:

```csharp
int[] numbers;

// Correct
numbers = new int[] { 10, 20, 30 };

// Also correct
int[] values = { 10, 20, 30 };
```

This is invalid\:

```csharp
int[] numbers;

// Error
numbers = { 10, 20, 30 };
```

---

## 5\. Accessing array elements

Array elements are accessed using their index.

**Important\:** Array indexing in C\# starts from zero.

Consider\:

```csharp
string[] countries =
{
    "Nepal",
    "India",
    "China",
    "Japan"
};
```

**Array index visualization**

Index 0 is the first element; index 3 is the fourth element.

To access an element\:

```csharp
Console.WriteLine(countries[0]);
Console.WriteLine(countries[2]);
```

Output\:

```text
Nepal
China
```

You can also modify an element\:

```csharp
countries[1] = "USA";

Console.WriteLine(countries[1]);
```

Output\:

```text
USA
```

### Array properties

Two useful properties are\:

| Property | Purpose |
|--------|--------|
| `Length` | Returns the total number of elements |
| `Rank` | Returns the number of dimensions |

Example\:

```csharp
int[] numbers = { 10, 20, 30, 40 };

Console.WriteLine(numbers.Length);
Console.WriteLine(numbers.Rank);
```

Output\:

```text
4
1
```

## 6\. Complete example: String array

Your reference book provides a program demonstrating declaration, initialization and accessing string-array elements.

Here is the same concept in a complete runnable program\:

```csharp

using System;

class ArrayTest
{
    public static void Main()
    {
        // Step 1: Array declaration
        string[] stringArray;

        // Step 2: Array initialization
        stringArray = new string[3]
        {
            "Element 1",
            "Element 2",
            "Element 3"
        };

        // Step 3: Accessing array elements
        Console.WriteLine(stringArray[0]);
        Console.WriteLine(stringArray[1]);
        Console.WriteLine(stringArray[2]);
    }
}
```

Output\:

```text
Element 1
Element 2
Element 3
```

### Accessing array elements using a loop

Instead of writing a separate statement for every element, we can use a loop.

```csharp
string[] countries =
{
    "Nepal",
    "India",
    "China",
    "Japan"
};

for (int i = 0; i < countries.Length; i++)
{
    Console.WriteLine(countries[i]);
}
```

This is particularly useful when arrays contain many elements.

---

# Part 3: Multidimensional Arrays

## 7\. What are multidimensional arrays?

An array can have more than one dimension.

A one-dimensional array stores elements in a single sequence.

A two-dimensional array stores elements in rows and columns, like a table or matrix.

A three-dimensional array adds another dimension.

Your textbook covers two-dimensional and three-dimensional arrays.

### A. One-dimensional array

```csharp
int[] numbers = { 10, 20, 30, 40 };
```

Visual representation\:

```text
[10] [20] [30] [40]
```

### B. Two-dimensional array

A two-dimensional array contains rows and columns.

Syntax\:

```csharp
data_type[,] array_name;
```

Example\:

```csharp
int[,] matrix = new int[2, 3];
```

This creates an array containing\:

- 2 rows.
- 3 columns.
- 6 total elements.

**Two-dimensional array visualization**

Example of a 2 × 3 array. Each element has a row index and a column index.

### Declaration and initialization

```csharp
int[,] matrix =
{
    { 1, 2, 3 },
    { 4, 5, 6 }
};
```

Accessing elements\:

```csharp
Console.WriteLine(matrix[0, 0]);
Console.WriteLine(matrix[0, 1]);
Console.WriteLine(matrix[1, 2]);
```

Output\:

```text
1
2
6
```

### Complete two-dimensional array program

```csharp

using System;

class MatrixExample
{
    static void Main()
    {
        int[,] matrix =
        {
            { 1, 2, 3 },
            { 4, 5, 6 }
        };

        for (int row = 0; row < matrix.GetLength(0); row++)
        {
            for (int col = 0; col < matrix.GetLength(1); col++)
            {
                Console.Write(matrix[row, col] + " ");
            }

            Console.WriteLine();
        }
    }
}
```

Output\:

```text
1 2 3
4 5 6
```

Let's understand two important methods\:

- `GetLength(0)` returns the number of rows.
- `GetLength(1)` returns the number of columns.

The outer loop controls rows, and the inner loop controls columns.

### C. Three-dimensional array

A three-dimensional array contains three indexes.

Syntax\:

```csharp
int[,,] arrayName = new int[2, 2, 3];
```

This creates\:

- 2 elements in the first dimension.
- 2 elements in the second dimension.
- 3 elements in the third dimension.

Total elements\:

$$
2 \times 2 \times 3 = 12
$$

Example\:

```csharp
int[,,] array3D =
{
    {
        { 1, 2, 3 },
        { 4, 5, 6 }
    },
    {
        { 7, 8, 9 },
        { 10, 11, 12 }
    }
};

Console.WriteLine(array3D[0, 0, 0]);
Console.WriteLine(array3D[1, 1, 2]);
```

Output\:

```text
1
12
```

Three-dimensional arrays are useful for representing data with three dimensions, such as layers of matrices.

### Types of arrays compared

| One-dimensional | Two-dimensional | Three-dimensional |
|--------|--------|--------|
| `int[]` | `int[,]` | `int[,,]` |
| One index | Two indexes | Three indexes |
| List of values | Rows and columns | Multiple layers |
| `a[0]` | `a[0,0]` | `a[0,0,0]` |

---

# Part 4: Strings in C\#

## 8\. What is a string?

Your textbook explains a string as a sequence of Unicode characters or an array of characters.

In C\#, a string stores text.

Example\:

```csharp
string name = "Sachin";

Console.WriteLine(name);
```

Output\:

```text
Sachin
```

You can also declare a string using the `String` class\:

```csharp
string name1 = "Sachin";

String name2 = "Nepal";
```

Both `string` and `String` refer to the same C\# type: `System.String`\.

### String array vs string

These are different concepts\:

```csharp
string name = "Sachin";
```

This is a single string.

```csharp
string[] names =
{
    "Ram",
    "Hari",
    "Sita"
};
```

This is an array containing multiple strings.

| String | String array |
|--------|--------|
| Stores one text value | Stores multiple string values |
| Type: `string` | Type: `string[]` |
| Example: `"Nepal"` | Example: `{"Nepal", "India"}` |

### Useful string operations

The following are additional practical C\# examples\:

```csharp
string name = "Sachin Sapkota";

Console.WriteLine(name.Length);
Console.WriteLine(name.ToUpper());
Console.WriteLine(name.ToLower());
Console.WriteLine(name.Contains("Sapkota"));
Console.WriteLine(name.Replace("Sachin", "Ram"));
```

Output\:

```text
14
SACHIN SAPKOTA
sachin sapkota
True
Ram Sapkota
```

Additional modern C\# note: Strings are immutable. This means operations such as `Replace()` return a new string instead of modifying the original string.

---

# Part 5: Practical implementation on Arch Linux

Let's create a small program that uses method overloading, string arrays and multidimensional arrays together.

Open your terminal\:

```bash
cd ~/Desktop/c_sharp
dotnet new console -n ArrayAndMethodPractice
cd ArrayAndMethodPractice
code .
```

Replace `Program.cs` with\:

```csharp

using System;

class Program
{
    // Method overloading
    static int Multiply(int a, int b)
    {
        return a * b;
    }

    static int Multiply(int a, int b, int c)
    {
        return a * b * c;
    }

    static void Main()
    {
        // String array
        string[] students =
        {
            "Ram",
            "Hari",
            "Sita"
        };

        Console.WriteLine("Student Names:");

        for (int i = 0; i < students.Length; i++)
        {
            Console.WriteLine(students[i]);
        }

        // Two-dimensional array
        int[,] marks =
        {
            { 80, 90 },
            { 70, 85 },
            { 95, 90 }
        };

        Console.WriteLine("\nStudent Marks:");

        for (int row = 0; row < marks.GetLength(0); row++)
        {
            for (int col = 0; col < marks.GetLength(1); col++)
            {
                Console.Write(marks[row, col] + " ");
            }

            Console.WriteLine();
        }

        // Method overloading calls
        Console.WriteLine("\nMultiplication:");

        Console.WriteLine(Multiply(10, 20));

        Console.WriteLine(Multiply(2, 3, 4));
    }
}
```

Run\:

```bash
dotnet run
```

Expected output\:

```text
Student Names:
Ram
Hari
Sita

Student Marks:
80 90
70 85
95 90

Multiplication:
200
24
```

---

# Part 6: Examination preparation

## Important definitions to memorize

| Term | Exam-ready definition |
|--------|--------|
| Method overloading | Defining multiple methods with the same name but different parameter lists. |
| Array | A collection of elements of the same data type stored under one variable name. |
| String | A sequence of Unicode characters. |
| Array index | A numerical position used to access an array element. |
| Multidimensional array | An array that contains more than one dimension. |
| Two-dimensional array | An array organized into rows and columns. |

## Important comparisons

| Method overloading | Method overriding |
|--------|--------|
| Same method name with different parameter lists | Derived class provides a new implementation of an inherited virtual or abstract method |
| Can occur in the same class | Requires inheritance |
| Compile-time polymorphism | Runtime polymorphism when invoked through a base reference |

| One-dimensional array | Multidimensional array |
|--------|--------|
| Contains one dimension | Contains two or more dimensions |
| Uses one index | Uses multiple indexes |
| Example: `int[]` | Example: `int[,]` |

## Likely examination questions

**Short-answer questions**

1. Define method overloading.
2. What is an array?
3. What is a string in C\#?
4. What is an array index?
5. What is a multidimensional array?
6. Differentiate string and string array.

**Long-answer questions**

1. Explain method overloading with a suitable C\# program.
2. Explain declaration, initialization and accessing of array elements.
3. Explain multidimensional arrays with examples.
4. Write a C\# program to declare and access a string array.
5. Write a C\# program to demonstrate a two-dimensional array.

---

## Practice quiz

**Arrays and methods quiz** (/5 answered)

---

## Unit 1 progress report

**Unit 1 - Language Preliminaries** (In progress)

Topics taught so far

---

**Remaining syllabus topics in Unit 1 include\:**

- Constructors and properties
- Indexers
- Inheritance, `base`, method hiding and overriding
- Polymorphism
- Structs and enums
- Abstract classes, sealed classes and interfaces
- Delegates and events
- Partial classes
- Collections and generics
- File I/O
- LINQ and lambda expressions
- Exceptions and attributes
- Asynchronous programming (`async`/`await`\)

**Next topic: Constructors and Properties in C\#.** These are essential for understanding classes, objects and the structure of ASP.NET Core applications.

## Response:
11/28/2026, 11:23:52 AM · gpt-6

> **Inspecting Lesson Source Pages and Files**
>
>
> ****
>
> 
>
> **Inspected lesson source files and analyzed images**
>
> 
>
> Worked for 1m 2s

# Day 1 - Unit 1: Strings and Object-Oriented Programming in C\#

I've checked the next pages of your reference book. We have reached two important topics\:

1. **String class\:** its properties and commonly used methods.
2. **Object-Oriented Programming (OOP)\:** the four pillars, classes, objects, fields and properties.

Let's study them in that order, using the textbook's terminology and examples.

---

## 1\. Strings in C\#

### 1.1 What is a string?

A string is a sequence of Unicode characters. In C\#, you can use a string to store text such as a person's name, an address, or a message.

```csharp
string name = "Sachin";
string message = "Hello, World!";
```

The `string` keyword is an alias for the .NET `System.String` class. This means both declarations are valid\:

```csharp
string name = "Sachin";
System.String city = "Kathmandu";
```

They represent the same type.

### 1.2 Creating a String Object

Your textbook describes several ways to create a string object\:

1. Assigning a string literal to a string variable.
2. Using a `String` class constructor.
3. Using the string concatenation operator (`+`\).
4. Retrieving a property or calling a method that returns a string.
5. Calling a formatting method to convert a value or object into its string representation.

**Example\:**

```csharp
using System;

class Program
{
    static void Main()
    {
        // 1. String literal
        string firstName = "Ram";
        string lastName = "Thapa";

        // 2. String concatenation
        string fullName = firstName + " " + lastName;
        Console.WriteLine(fullName);

        // 3. String constructor
        char[] letters = { 'H', 'e', 'l', 'l', 'o' };
        string greeting = new string(letters);
        Console.WriteLine(greeting);

        // 4. String.Join()
        string[] words = { "Hello", "From", "C#", "World" };
        string sentence = String.Join(" ", words);
        Console.WriteLine(sentence);

        // 5. String.Format()
        string formatted = String.Format(
            "Welcome, {0}", firstName);

        Console.WriteLine(formatted);
    }
}
```

Expected output\:

```text
Ram Thapa
Hello
Hello From C# World
Welcome, Ram
```

### 1.3 Properties of the String Class

The reference book lists two properties\:

| Property | Description |
|--------|--------|
| `Chars` | Gets the character at a specified position in a string. |
| `Length` | Gets the number of characters in a string. |

Example\:

```csharp
string name = "Sachin";

Console.WriteLine(name.Length);
Console.WriteLine(name[0]);
Console.WriteLine(name[2]);
```

Output\:

```text
6
S
c
```

Remember that string indexing starts at `0`\.

### 1.4 Important String Methods

Your reference book lists many methods. You should understand their purposes and be able to write simple examples.

| Method | Purpose |
|--------|--------|
| `Compare()` | Compares two strings. |
| `Concat()` | Joins two or more strings. |
| `Contains()` | Checks whether a string contains specified text. |
| `Copy()` | Creates a copy of a string. |
| `EndsWith()` | Checks whether a string ends with specified text. |
| `Equals()` | Checks whether two strings are equal. |
| `Format()` | Formats values into a string. |
| `IndexOf()` | Finds the first occurrence of a character or string. |
| `Insert()` | Inserts text at a specified position. |
| `IsNullOrEmpty()` | Checks whether a string is null or empty. |
| `Join()` | Joins elements of an array using a separator. |
| `LastIndexOf()` | Finds the last occurrence of a character or string. |
| `Remove()` | Removes characters from a string. |
| `Replace()` | Replaces specified characters or text. |
| `Split()` | Splits a string into an array. |
| `StartsWith()` | Checks whether a string starts with specified text. |
| `ToCharArray()` | Converts a string into a character array. |
| `ToLower()` | Converts a string to lowercase. |
| `ToUpper()` | Converts a string to uppercase. |
| `Trim()` | Removes leading and trailing whitespace. |

**Practical example using common methods\:**

```csharp
using System;

class Program
{
    static void Main()
    {
        string text = "  Hello ASP.NET Core  ";

        Console.WriteLine(text.Trim());
        Console.WriteLine(text.ToUpper());
        Console.WriteLine(text.ToLower());

        Console.WriteLine(text.Contains("ASP.NET"));
        Console.WriteLine(text.StartsWith("  Hello"));

        Console.WriteLine(text.Replace("Core", "MVC"));

        Console.WriteLine(text.IndexOf("ASP.NET"));

        string[] words = text.Trim().Split(' ');

        foreach (string word in words)
        {
            Console.WriteLine(word);
        }
    }
}
```

### Important concept: Strings are immutable

In C\#, strings are immutable. This means that once a string object is created, its contents cannot be changed.

For example\:

```csharp
string name = "Ram";

name = name.ToUpper();

Console.WriteLine(name);
```

Output\:

```text
RAM
```

`ToUpper()` does not modify the original string object. It returns a new string, which is then assigned to `name`\.

(Exam point) Be prepared to explain the `Length` and `Chars` properties and write short examples of `Compare()`, `Concat()`, `Contains()`, `Replace()`, `Split()`, `ToUpper()` and `ToLower()`\.

---

## 2\. Object-Oriented Programming (OOP) in C\#

Your textbook introduces OOP immediately after the String class.

### 2.1 What is OOP?

Object-Oriented Programming is a programming approach in which programs are organized around **objects and classes**\.

An object contains data and methods that operate on that data.

C\# provides full support for four important OOP principles\:

[![mind structure flat web icon concept](https://images.openai.com/static-rsc-4/dCQNfwrTn9td9A4NjYNcb4i_qA8tC8N2BA66yAHdnuZu-PP_bQUsZ5Z4YUG0UyYxbiviyROa0HrckzFnkRn0GmKWhVzFX2asMipJvbThuqwirMa5V__KCymkzxCwJXq2yXagrg8_R9vN6L5SIhW0LRNA-kULEWpR4poYGbxp-j-Z_AEe1DYGOqZsV0UcTSwn?purpose=fullsize)](https://media.gettyimages.com/id/2202668304/vector/mind-structure-flat-web-icon-concept.jpg?b=1&c=OZY5ndzCflniLFXa6YupqrBIRbIbJ3WZZkdIwtURaGY%3D&k=20&s=612x612&w=0)

**1\. Abstraction**

Hiding unnecessary implementation details and showing only the essential features to the user.

Example: You drive a car using the steering wheel and pedals without needing to understand the engine's internal working.

---

[![\[Python 100일 챌린지\] Day 37 - 캡슐화와 정보 은닉 심화 | Park Labs](https://images.openai.com/static-rsc-4/sKqqtOFS1hvNNE18XgGOK7dzdLMAtcKDPlmCoLHUPVXDJGMBk0MtDg8nx5S6hr9IOk4XaTEY1aNRfw4g0L1Kbl8uPQfjfp4zUv7_2jJ6qyfUKCb3sHa2NSQlY7d2paWn9HwzDNBh12MqRckcwK8YBBPoxJTY9MpGdzwoSROXtd2iOLWMT12lEcKUf27ar0Qi?purpose=fullsize)](https://blog.park-labs.com/posts/python-100days-day37-encapsulation/)

**2\. Encapsulation**

Combining related data and methods into a single unit (class) and controlling access to that data.

Example: A bank account keeps its balance private and provides methods to deposit or withdraw money.

---

[![\[Python 100일 챌린지\] Day 35 - 상속의 기초 | Park Labs](https://images.openai.com/static-rsc-4/ehvwZ7Hk5YAL0Q1HHvrpjg2xuP0Q_KIAJz2BQX5aacY5wD2tVUBU3QWph7gJCdw-XJneWxT30Nj6Wh9GoWqCGdgr0ncZfTbsedmZD2iAk-v-uW2yo3Ao3_uQZvhMLvJRR5GScN3hxSDtSFLcdgrBvUlOO9G-2JcnSN3Ky8sunfFHEMgczz9GWsP9DHyBDNuv?purpose=fullsize)](https://blog.park-labs.com/posts/python-100days-day35-inheritance/)

**3\. Inheritance**

Creating a new class based on an existing class. The new class can reuse members of the existing class.

Example: A `Car` class can inherit common features from a `Vehicle` class.

---

[![What is Polymorphism? - Scaler Topics](https://images.openai.com/static-rsc-4/zekv3cJCMZDwmGwpgs9OgIdfDFfJDnaB_ilIyrLpJzQ5tZQuuso3p5hbGLN0dEj67yCLr-oQSay6kQhfv-bsh55NaJjeGMp68Ghcg5EplzNKNASACv38lJDSvpvok7MCTLux6jZH02bm3z15PSVrpMOKVGGqCHNC3LiLT_RfV2GIyIMC2q5nVOxPLvzXK-Ka?purpose=fullsize)](https://www.scaler.com/topics/polymorphism-in-oops/)

**4\. Polymorphism**

The ability to use different classes through a common interface or base type, while each class provides its own behavior.

Example: Different animals can have a `MakeSound()` method, but each animal makes a different sound.

**Easy way to remember\:**

- Abstraction = Hide complexity.
- Encapsulation = Protect and group data.
- Inheritance = Reuse existing class features.
- Polymorphism = One common interface, different behaviors.

These four definitions are important for theory questions.

---

## 3\. Classes and Objects

### 3.1 What is a class?

A class is a blueprint or template used to create objects.

It defines the data and behavior that its objects can have.

For example, imagine a student management system. A `Student` class can define properties such as name, age and roll number, along with methods such as `DisplayDetails()`\.

**Syntax\:**

```csharp
class Student
{
    // Fields
    // Properties
    // Methods
}
```

### 3.2 What is an object?

An object is an instance of a class.

The process of creating an object is called **instantiation**\.

Think about it this way\:

**Class: Student**

Blueprint / Template

- Name
- Age
- DisplayDetails()

Create objects (instantiation)

**Object 1**

Name: Ram

Age: 21

**Object 2**

Name: Sita

Age: 22

### 3.3 Creating a class and object in C\#

```csharp
using System;

class Student
{
    public string Name;
    public int Age;

    public void DisplayDetails()
    {
        Console.WriteLine("Name: " + Name);
        Console.WriteLine("Age: " + Age);
    }
}

class Program
{
    static void Main()
    {
        // Creating an object
        Student student1 = new Student();

        // Assigning values
        student1.Name = "Ram";
        student1.Age = 21;

        // Calling method
        student1.DisplayDetails();
    }
}
```

Output\:

```text
Name: Ram
Age: 21
```

Understand this statement carefully\:

```csharp
Student student1 = new Student();
```

- `Student` \= class name and variable type.
- `student1` \= object reference variable.
- `new` \= creates a new object.
- `Student()` \= invokes the class constructor (we will study constructors separately).

---

## 4\. Class Members

According to your reference book, a class can contain different members\:

- **Fields\:** Store data.
- **Properties\:** Provide controlled access to data.
- **Methods\:** Define the behavior of a class.
- **Events\:** Provide communication between different classes and objects.

Let's understand the most important ones.

### 4.1 Fields

A field is a variable declared inside a class. It stores information about an object.

Example\:

```csharp
class Student
{
    public string name;
    public int age;
}
```

Here, `name` and `age` are fields.

We can access them using an object\:

```csharp
Student s1 = new Student();

s1.name = "Ram";
s1.age = 21;
```

### 4.2 Properties

A property provides a controlled way to read and write the values of fields.

Properties use two important accessors\:

- `get` - retrieves or reads a value.
- `set` - assigns or changes a value.

**Example\:**

```csharp
class Student
{
    private int age;

    public int Age
    {
        get
        {
            return age;
        }
        set
        {
            age = value;
        }
    }
}
```

Let's understand it\:

| Code | Meaning |
|--------|--------|
| `private int age;` | Private field that stores the age. |
| `public int Age` | Public property. |
| `get` | Returns the stored age. |
| `set` | Assigns a new age. |
| `value` | Special keyword containing the value being assigned. |

Usage\:

```csharp
Student s1 = new Student();

s1.Age = 21;                  // Calls set
Console.WriteLine(s1.Age);   // Calls get
```

Output\:

```text
21
```

### 4.3 Auto-Implemented Properties

Your reference book also explains auto-implemented properties.

When you don't need to write custom logic inside `get` and `set`, C\# provides a shorter syntax.

```csharp
class Student
{
    public int Age { get; set; }
}
```

The compiler automatically provides the backing storage for this property.

Usage\:

```csharp
Student s1 = new Student();

s1.Age = 22;

Console.WriteLine(s1.Age);
```

Output\:

```text
22
```

### 4.4 Property with a Private Field

The textbook also demonstrates properties with explicit fields.

```csharp
class SampleClass
{
    private int _sample;

    public int Sample
    {
        get => _sample;
        set => _sample = value;
    }
}
```

This is another way of writing the same property logic.

### 4.5 Complete Practical Example

Let's create a small student management program using fields, properties and methods.

```csharp
using System;

class Student
{
    private int age;

    public string Name { get; set; }

    public int Age
    {
        get
        {
            return age;
        }
        set
        {
            if (value > 0)
            {
                age = value;
            }
        }
    }

    public void Display()
    {
        Console.WriteLine("Name: " + Name);
        Console.WriteLine("Age: " + Age);
    }
}

class Program
{
    static void Main()
    {
        Student s1 = new Student();

        s1.Name = "Sachin";
        s1.Age = 22;

        s1.Display();
    }
}
```

Output\:

```text
Name: Sachin
Age: 22
```

Notice how the private field `age` is accessed through the public `Age` property. This is a simple example of encapsulation.

---

## 5\. Difference Between Field and Property

This is a useful examination question.

| Field | Property |
|--------|--------|
| Stores data directly. | Provides access to data. |
| Usually declared as a variable. | Declared using `get` and/or `set` accessors. |
| Can be public or private. | Can be public, private or other accessibility levels. |
| Does not have built-in accessor logic. | Can contain validation or other logic. |

Example\:

```csharp
class Student
{
    public string name;          // Field

    public string Name           // Property
    {
        get { return name; }
        set { name = value; }
    }
}
```

## 6\. Class vs Structure (Struct)

Your textbook briefly introduces structures as another C\# type.

A structure is useful for representing smaller data values. Unlike classes, structures are value types and do not support class inheritance.

Example\:

```csharp
struct Point
{
    public int X;
    public int Y;
}
```

Creating a structure variable\:

```csharp
Point p;

p.X = 10;
p.Y = 20;

Console.WriteLine(p.X);
Console.WriteLine(p.Y);
```

| Class | Structure |
|--------|--------|
| Reference type. | Value type. |
| Supports class inheritance. | Cannot inherit from another struct or class. |
| Can contain fields, properties and methods. | Can also contain fields, properties and methods. |
| Commonly used for objects with identity and behavior. | Commonly used for small data values. |

---

## 7\. Practical work on Arch Linux

Let's put today's topics into your existing C\# learning repository.

From your terminal\:

```bash
cd ~/Desktop/c_sharp

mkdir -p 01_DataTypes/StringsAndOOP

cd 01_DataTypes/StringsAndOOP

dotnet new console
```

Open `Program.cs` in VS Code and try the complete Student example above.

Run\:

```bash
dotnet run
```

You can also build without running\:

```bash
dotnet build
```

---

## 8\. Examination preparation

### Important questions from today's topics

(High priority)

1. What is a string in C\#? Explain the properties and methods of the String class.
2. Explain any five methods of the String class with examples.
3. What is Object-Oriented Programming? Explain its four principles.
4. Define class and object with a suitable example.
5. What are class members? Explain fields, properties and methods.
6. Differentiate between fields and properties.
7. Explain `get` and `set` accessors with an example.
8. Differentiate between class and structure.

### Quick knowledge check

**Unit 1 practice quiz** (/5 answered)

## Progress in Unit 1

We've now covered\:

- C\# introduction and .NET architecture.
- Basic C\# program structure.
- Flow control statements.
- Access modifiers and methods.
- Method overloading.
- Arrays and multidimensional arrays.
- Strings and String class methods.
- OOP principles, classes, objects, fields and properties.

**Next topic\:** Constructors in C\# - default constructors, parameterized constructors, constructor overloading and how objects are initialized.

## Response:
11/28/2026, 11:26:04 AM · gpt-6

> **Inspecting Further Source Pages and PDF Metadata**
>
>
> ****
>
> 
>
> **Inspected PDF metadata and analyzed source page contact sheets**
>
> 
>
> Worked for 31s

# Day 1 - Unit 1: Constructors in C\#

We are continuing from the **Constructor** section of your reference book, around printed pages 38-40.

This is an important topic because constructors are used whenever we create objects in C\#.

## 1\. What is a constructor?

A **constructor** is a special method of a class that is automatically invoked whenever an instance (object) of that class is created.

Its main purpose is to initialize the data members of a class.

For example, imagine creating a student object. When the object is created, we may want to automatically assign\:

- Student name
- Student age
- Student ID

A constructor helps us do this.

### Syntax

```csharp
class Student
{
    public Student()
    {
        // Initialization code
    }
}
```

Notice these important points\:

- The constructor name must be the same as the class name.
- It does not have a return type, not even `void`\.
- It is automatically called when an object is created.
- It can contain statements used to initialize class members.

## 2\. Important characteristics of constructors

Your reference book lists the following points\:

1. A constructor must have the same name as the class.
2. A constructor cannot be `abstract`, `final`, `static` or `synchronized` in the ordinary constructor form described there.
3. Within a class, you can create only one static constructor.
4. A constructor does not have any return type, not even `void`\.
5. A static constructor cannot be a parameterized constructor.
6. A class can have any number of constructors, provided their parameter lists are different.
7. Access modifiers can control which other classes can call a constructor.

**Important C\# clarification\:** C\# does support static constructors. They are a separate special kind of constructor, which we will distinguish below. C\# does not use the Java-style `final` or `synchronized` constructor modifiers.

---

## 3\. Default Constructor

A constructor with no parameters is called a **default constructor** in your textbook.

It is used to initialize an object without requiring values from the caller.

### Example

```csharp
using System;

class Student
{
    int age;
    string name;

    // Default constructor
    public Student()
    {
        Console.WriteLine("Constructor Called");
    }
}

class Program
{
    static void Main()
    {
        Student s1 = new Student();
    }
}
```

Output\:

```text
Constructor Called
```

Understand this statement\:

```csharp
Student s1 = new Student();
```

When C\# executes `new Student()`, it creates the object and invokes the constructor.

### Default values in C\#

Your textbook explains that fields receive default values if you don't initialize them.

For example\:

| Data type | Default value |
|--------|--------|
| `int` | `0` |
| `double` | `0.0` |
| `float` | `0.0` |
| `bool` | `false` |
| `char` | `'\0'` |
| Reference types such as `string` | `null` |

Let's see it\:

```csharp
using System;

class Student
{
    int age;
    string name;

    public Student()
    {
        Console.WriteLine("Student object created");
    }

    public void Display()
    {
        Console.WriteLine("Age: " + age);
        Console.WriteLine("Name: " + name);
    }
}

class Program
{
    static void Main()
    {
        Student s1 = new Student();

        s1.Display();
    }
}
```

Output\:

```text
Student object created
Age: 0
Name:
```

The empty output after `Name:` is because the string field contains `null`\.

**Important distinction\:**

If you don't write any instance constructor, C\# normally provides an implicit parameterless constructor.

But if you write your own parameterized constructor, C\# no longer automatically provides that implicit parameterless constructor.

This distinction is frequently useful when debugging object creation.

---

## 4\. Parameterized Constructor

A constructor having at least one parameter is called a **parameterized constructor**\.

It allows us to initialize different objects with different values.

### Example

```csharp
using System;

class Student
{
    string name;
    int id;

    // Parameterized constructor
    public Student(string studentName, int studentId)
    {
        name = studentName;
        id = studentId;
    }

    public void Display()
    {
        Console.WriteLine("Name: " + name);
        Console.WriteLine("ID: " + id);
    }
}

class Program
{
    static void Main()
    {
        Student s1 = new Student("Ram", 101);
        Student s2 = new Student("Sita", 102);

        s1.Display();
        s2.Display();
    }
}
```

Output\:

```text
Name: Ram
ID: 101
Name: Sita
ID: 102
```

Notice that we passed values while creating objects\:

```csharp
Student s1 = new Student("Ram", 101);
```

The values `"Ram"` and `101` are passed to the constructor.

The constructor assigns those values to the class fields.

### Why is `this` keyword used?

Your textbook's parameterized constructor example uses `this`\.

Let's understand it.

```csharp
class Student
{
    string name;
    int id;

    public Student(string name, int id)
    {
        this.name = name;
        this.id = id;
    }
}
```

Here\:

- `this.name` refers to the class field.
- `name` refers to the constructor parameter.
- `this.id` refers to the class field.
- `id` refers to the constructor parameter.

The `this` keyword refers to the current object.

Without `this`, the parameter and field would have the same name, making the assignment confusing.

---

## 5\. Difference Between Default and Parameterized Constructors

| Default constructor | Parameterized constructor |
|--------|--------|
| Has no parameters. | Has one or more parameters. |
| Initializes an object without receiving values from the caller. | Initializes an object using values supplied by the caller. |
| Can be written explicitly by the programmer. | Must be declared with parameters. |
| Example: `Student()` | Example: `Student("Ram", 101)` |

### Example combining both constructors

A class can have more than one constructor. This is called **constructor overloading**\.

```csharp
using System;

class Student
{
    string name;
    int age;

    // Default constructor
    public Student()
    {
        name = "Unknown";
        age = 0;
    }

    // Parameterized constructor
    public Student(string n, int a)
    {
        name = n;
        age = a;
    }

    public void Display()
    {
        Console.WriteLine("Name: " + name);
        Console.WriteLine("Age: " + age);
    }
}

class Program
{
    static void Main()
    {
        Student s1 = new Student();
        Student s2 = new Student("Ram", 21);

        s1.Display();
        s2.Display();
    }
}
```

Output\:

```text
Name: Unknown
Age: 0
Name: Ram
Age: 21
```

Both constructors have the same name, but their parameter lists are different.

The compiler determines which constructor to call based on the arguments.

---

## 6\. Static Constructor

A static constructor is a special constructor used to initialize static members of a class.

Important characteristics\:

- It is declared using the `static` keyword.
- It has no parameters.
- It has no access modifier.
- It executes automatically before the class is first used.
- A class can have only one static constructor.

Example\:

```csharp
using System;

class College
{
    public static string collegeName;

    static College()
    {
        collegeName = "Tribhuvan University";
        Console.WriteLine("Static constructor called");
    }

    public College()
    {
        Console.WriteLine("Instance constructor called");
    }
}

class Program
{
    static void Main()
    {
        College c1 = new College();

        Console.WriteLine(College.collegeName);
    }
}
```

Output\:

```text
Static constructor called
Instance constructor called
Tribhuvan University
```

The static constructor initializes the class-level data, while the instance constructor initializes an individual object's data.

---

## 7\. Constructor vs Normal Method

This is another useful examination comparison.

| Constructor | Normal method |
|--------|--------|
| Has the same name as the class. | Can have any valid method name. |
| Has no return type. | Must specify a return type, such as `void`, `int` or `string`\. |
| Called automatically during object creation. | Usually called explicitly. |
| Used mainly for object initialization. | Used to perform operations. |
| Can be overloaded. | Can also be overloaded. |

---

## 8\. Practical task

Create a console project in your existing repository\:

```bash
cd ~/Desktop/c_sharp

mkdir -p 01_DataTypes/Constructors

cd 01_DataTypes/Constructors

dotnet new console
```

Write this program in `Program.cs`\:

```csharp
using System;

class Book
{
    string title;
    double price;

    public Book()
    {
        title = "Unknown";
        price = 0;
    }

    public Book(string title, double price)
    {
        this.title = title;
        this.price = price;
    }

    public void Display()
    {
        Console.WriteLine($"Book: {title}");
        Console.WriteLine($"Price: {price}");
    }
}

class Program
{
    static void Main()
    {
        Book b1 = new Book();

        Book b2 = new Book("C# Programming", 1200);

        b1.Display();
        Console.WriteLine();

        b2.Display();
    }
}
```

Run it\:

```bash
dotnet run
```

Expected output\:

```text
Book: Unknown
Price: 0

Book: C# Programming
Price: 1200
```

---

## 9\. Examination questions

(Important)

1. Define a constructor. Explain its characteristics.
2. What is a default constructor? Explain with a C\# program.
3. What is a parameterized constructor? Explain with an example.
4. Differentiate between default and parameterized constructors.
5. Differentiate between constructors and methods.
6. What is constructor overloading? Explain with an example.
7. What is a static constructor? Explain its characteristics.
8. Explain the use of the `this` keyword in C\#.

## 10\. Quick revision

- Constructor = Special member used to initialize objects.
- Default constructor = Constructor without parameters.
- Parameterized constructor = Constructor with parameters.
- Constructor overloading = Multiple constructors with different parameter lists.
- Static constructor = Initializes static class members.
- `this` \= Refers to the current object.

---

## What's next?

(Next topic in reference book)

**Inheritance in C\#**

Your reference book moves from constructors to inheritance. We'll cover\:

1. What is inheritance?
2. Base class and derived class.
3. Types of inheritance.
4. The `base` keyword.
5. Method overriding.
6. Method hiding using `new`\.
7. Multiple inheritance and interfaces in C\#.

This is a particularly important OOP topic for both theory and programming questions.

## Response:
11/28/2026, 11:29:28 AM · gpt-6

> **Rendering PDF Pages 50–57**
>
>
> ****
>
> 
>
> **Rendered and analyzed PDF pages 50–57**
>
> 
>
> Worked for 31s

# Day 1 - Unit 1: Inheritance in C\#

We've reached the **Inheritance** section of your reference book. This is one of the four main principles of Object-Oriented Programming (OOP).

The book covers base and derived classes, reusability, the `base` keyword, method overriding, method hiding, and then structures and enumerations.

Let's work through these in order.

## 1\. What is inheritance?

**Inheritance** is an important pillar of Object-Oriented Programming. It is a mechanism in which one class can acquire the features (fields and methods) of another class.

In simple words, inheritance allows us to reuse code from an existing class instead of writing the same code again.

For example, imagine a `Vehicle` class containing common features such as brand, speed and starting behavior. A `Car` class can inherit those features and add its own features.

**Base class: Vehicle**

Common fields and methods

- Brand
- Speed
- Start()

Inheritance

**Car**

Derived class

- NumberOfDoors
- Drive()

**Motorcycle**

Derived class

- HasSidecar
- Ride()

### Important terminology

| Term | Meaning |
|--------|--------|
| Base class | The class whose members are inherited. |
| Parent class | Another name for base class. |
| Derived class | The class that inherits from another class. |
| Child class | Another name for derived class. |
| Reusability | Reusing existing code instead of rewriting it. |

## 2\. Syntax of inheritance in C\#

The reference book uses the following syntax\:

```csharp
class DerivedClass : BaseClass
{
    // Members of derived class
}
```

The colon (`:`\) indicates inheritance in C\#.

For example\:

```csharp
class Vehicle
{
    public void Start()
    {
        Console.WriteLine("Vehicle started");
    }
}

class Car : Vehicle
{
    public void Drive()
    {
        Console.WriteLine("Car is driving");
    }
}
```

Here\:

- `Vehicle` is the base class.
- `Car` is the derived class.
- `Car` inherits the accessible members of `Vehicle`\.

### Complete program

```csharp
using System;

class Vehicle
{
    public void Start()
    {
        Console.WriteLine("Vehicle started");
    }
}

class Car : Vehicle
{
    public void Drive()
    {
        Console.WriteLine("Car is driving");
    }
}

class Program
{
    static void Main()
    {
        Car myCar = new Car();

        myCar.Start();  // Inherited method
        myCar.Drive();  // Own method
    }
}
```

Output\:

```text
Vehicle started
Car is driving
```

Notice that we created only a `Car` object, but it can call both `Start()` and `Drive()`\.

That is the main benefit of inheritance.

## 3\. Advantages of inheritance

Your reference book highlights these important advantages\:

1. **Code reusability\:** We can reuse existing class members.
2. **Extensibility\:** We can create new classes by extending existing classes.
3. **Maintainability\:** Common functionality can be maintained in one base class.
4. **Reduced duplication\:** We do not need to write the same code repeatedly.

**Exam definition\:** Inheritance is a mechanism in which a derived class acquires the accessible fields and methods of a base class. It promotes code reusability and extensibility.

---

## 4\. Types of inheritance

Let's understand the common inheritance structures.

**A. Single inheritance**

One derived class inherits from one base class.

[![Python Inheritance Explained: Types and Use Cases | Codecademy](https://images.openai.com/static-rsc-4/eYNcZX4Y2QEFXl0vhCYg-fS2jMdNaINa9T22DvAHv4V7gQKd8O-qd7Nxuwa4diz37pdkXnrPWJWaqCLpGS3AxVT7kkQMSX773hAuDiNNEma421o74j287ZJV93zgy8i83Wt9D2klutLzSEwdkZoDh978JFSCAA5EeBwdIv8rho5hHXMkENt3o-bZqZEv9NQc?purpose=fullsize)](https://www.codecademy.com/article/what-is-python-inheritance)

```csharp
class Animal { }
class Dog : Animal { }
```

**B. Multilevel inheritance**

A class inherits from a derived class, forming a chain.

[![Parent -Child Relationship ??? Inheritance…. | by Shifana Tasneem | Medium](https://images.openai.com/static-rsc-4/dTUoFIZWG53AjGe4LRpsZFqXDHaCNGDN4MCcAIBFkeLoe0YUDdwkuFke8s4-F107xYjKCljFAunzDy5N_Lcn3qDml4rLssQ7jd4aPfPD4kR_ydjA3tJUG7P-oi5YOu-kKME585Au_Z_vIR9WnrV2qmHomRpA4UQfZCENfD3A26HUxEVoa1SLnb8IYgnBuhMN?purpose=fullsize)](https://medium.com/%40shifanatasneem28/parent-child-relationship-inheritance-6542b3d879c1)

```csharp
class Animal { }
class Dog : Animal { }
class Puppy : Dog { }
```

**C. Hierarchical inheritance**

Multiple derived classes inherit from the same base class.

[![INHERITANCE IN C#. Inheritance is the process by which an… | by Johnson | Medium](https://images.openai.com/static-rsc-4/J0BniGbMf5IQIU1kcT2D2zEvqacVH8oEr-KZkaNFKuWQQU6Jw08qoRMoq69S7AXaRD87pX0OnZ7TyhokNGcQTxmoDIUaQ7CED1GCkJhsvrXT4Ez2FZm2mlsXFq0x3zCLmoEVXVjzzVtjj0T6oWheuzUAcdH4M-I5QIg6HmYnYEM0vpll1XJZ0PoMeX82PwxJ?purpose=fullsize)](https://medium.com/%40jermaine_jay/inheritance-in-c-d3d9804fa24b)

```csharp
class Animal { }
class Dog : Animal { }
class Cat : Animal { }
```

**D. Multiple inheritance**

One class inherits from multiple base classes.

[![Understanding Python Classes, Objects, __init__, self, Inheritance, Polymorphism, Encapsulation, and Interfaces | by W Shamim | Medium](https://images.openai.com/static-rsc-4/ovz7KIQm14DpAcv8NDsY1vcoZhnko9PhDhec9E3HiAPZlDTj1jVluxAIS8BWhYR6xd35kMStfO60VMFkNfW19cxkLVW4ej2eb5F6ykotNLfWizZ5J5mpeG_N7heidrsQbRZj8O89sZhhbs4gV0iILo66DAFgtnyQmdrQJQJO5yVUCiZBCENIPbGxiJDXPd4L?purpose=fullsize)](https://medium.com/%40Shamimw/understanding-python-classes-objects-init-self-inheritance-polymorphism-encapsulation-f916ed99388e)

(C\# limitation)

C\# does not allow a class to inherit directly from multiple classes.

This is not valid\:

```csharp
class C : A, B { }
```

However, C\# supports multiple inheritance of interfaces\:

```csharp
interface IPrinter { }
interface IScanner { }

class Machine : IPrinter, IScanner { }
```

This allows a class to implement multiple interfaces.

**Remember for the exam\:** C\# supports single, multilevel and hierarchical class inheritance. It does not support multiple inheritance through classes, but supports implementing multiple interfaces.

## 5\. Accessing base class members

Your reference book explains that a derived class can access inherited members depending on their access modifiers.

Consider this example\:

```csharp
using System;

class Shape
{
    protected int width;
    protected int height;

    public void SetWidth(int w)
    {
        width = w;
    }

    public void SetHeight(int h)
    {
        height = h;
    }
}

class Rectangle : Shape
{
    public int GetArea()
    {
        return width * height;
    }
}

class Program
{
    static void Main()
    {
        Rectangle rect = new Rectangle();

        rect.SetWidth(10);
        rect.SetHeight(5);

        Console.WriteLine("Area: " + rect.GetArea());
    }
}
```

Output\:

```text
Area: 50
```

Let's understand `protected`\.

| Access modifier | Accessible from derived class? |
|--------|--------|
| `public` | Yes |
| `protected` | Yes |
| `private` | No, not directly |
| `internal` | Yes, within the same assembly |
| `protected internal` | Yes, under either protected or internal access rules |
| `private protected` | Yes, within the same assembly and through derived classes |

**Important\:** A `protected` member can be accessed inside a derived class, but normally cannot be accessed directly through an object from unrelated code.

For example, this is invalid\:

```csharp
Rectangle rect = new Rectangle();

// rect.width = 10; // Error: width is protected
```

---

## 6\. The `base` keyword

The `base` keyword is used inside a derived class to access members of its immediate base class.

Your reference book explains three important uses.

### 6.1 Accessing a base class method

```csharp
using System;

class Animal
{
    public void Eat()
    {
        Console.WriteLine("Animal is eating");
    }
}

class Dog : Animal
{
    public void Eat()
    {
        base.Eat();

        Console.WriteLine("Dog is eating");
    }
}

class Program
{
    static void Main()
    {
        Dog d = new Dog();

        d.Eat();
    }
}
```

Output\:

```text
Animal is eating
Dog is eating
```

Here\:

```csharp
base.Eat();
```

calls the `Eat()` method of the base class.

### 6.2 Accessing a base class field

Suppose both classes contain a field named `color`\.

```csharp
using System;

class Animal
{
    public string color = "White";
}

class Dog : Animal
{
    public string color = "Black";

    public void Display()
    {
        Console.WriteLine(color);
        Console.WriteLine(base.color);
    }
}

class Program
{
    static void Main()
    {
        Dog d = new Dog();

        d.Display();
    }
}
```

Output\:

```text
Black
White
```

Explanation\:

- `color` refers to the derived class field.
- `base.color` refers to the base class field.

### 6.3 Calling a base class constructor

The `base` keyword can also call a constructor of the base class.

```csharp
using System;

class Animal
{
    public Animal(string name)
    {
        Console.WriteLine("Animal: " + name);
    }
}

class Dog : Animal
{
    public Dog() : base("Dog")
    {
        Console.WriteLine("Dog constructor");
    }
}

class Program
{
    static void Main()
    {
        Dog d = new Dog();
    }
}
```

Output\:

```text
Animal: Dog
Dog constructor
```

The `: base("Dog")` part passes a value to the base class constructor.

**Remember these three uses of `base`\:**

1. `base.Method()` - calls a base class method.
2. `base.field` - accesses a base class field.
3. `: base(arguments)` - calls a base class constructor.

---

## 7\. Method Overriding

Your reference book next explains **Method Overriding**\.

Method overriding allows a derived class to provide its own implementation of a method already defined in the base class.

In C\#, method overriding uses the `virtual` and `override` keywords.

- `virtual` - allows a base class method to be overridden.
- `override` - provides the new implementation in the derived class.

### Example

```csharp
using System;

class Animal
{
    public virtual void MakeSound()
    {
        Console.WriteLine("Animal makes a sound");
    }
}

class Dog : Animal
{
    public override void MakeSound()
    {
        Console.WriteLine("Dog barks");
    }
}

class Program
{
    static void Main()
    {
        Dog d = new Dog();

        d.MakeSound();
    }
}
```

Output\:

```text
Dog barks
```

The derived class replaces the inherited behavior with its own implementation.

### Why do we use method overriding?

Suppose we have multiple animal types\:

- Dog makes a barking sound.
- Cat makes a meowing sound.
- Cow makes a mooing sound.

We can define a common `MakeSound()` method in the base class and override it in each derived class.

This makes our program easier to extend and maintain.

### Runtime polymorphism

Method overriding is an important way of achieving runtime polymorphism.

Consider\:

```csharp
Animal animal = new Dog();

animal.MakeSound();
```

Output\:

```text
Dog barks
```

Although the variable type is `Animal`, the actual object is `Dog`\. C\# invokes the overridden method according to the actual object's runtime type.

This is called **runtime polymorphism** or **dynamic method dispatch**\.

---

## 8\. Method Hiding

Your reference book distinguishes method overriding from **Method Hiding**\.

Method hiding occurs when a derived class declares a method with the same name as a method in its base class and uses the `new` keyword.

### Example

```csharp
using System;

class BaseClass
{
    public void Display()
    {
        Console.WriteLine("Base class display method");
    }
}

class SubClass : BaseClass
{
    public new void Display()
    {
        Console.WriteLine("Sub class display method");
    }
}

class Program
{
    static void Main()
    {
        SubClass obj = new SubClass();

        obj.Display();
    }
}
```

Output\:

```text
Sub class display method
```

The `new` keyword indicates that the derived class method hides the base class method.

### Difference between overriding and hiding

| Method overriding | Method hiding |
|--------|--------|
| Uses `virtual` in the base class and `override` in the derived class. | Uses `new` in the derived class. |
| Supports runtime polymorphism. | Does not provide overriding-based runtime polymorphism. |
| The actual object's runtime type determines the overridden method. | The reference's compile-time type determines which hidden method is selected. |
| Changes inherited behavior. | Hides the base class member with another member. |

**Very important example\:**

```csharp
BaseClass obj = new SubClass();

obj.Display();
```

- With overriding, the derived implementation runs.
- With method hiding, the base implementation runs.

This is a common conceptual examination question.

---

## 9\. Structures in C\#

After inheritance, your reference book introduces **Structures (structs)**\.

A structure is a user-defined value type that can contain data members and methods.

It is similar to a class in many ways, but there are important differences.

### Example

```csharp
using System;

struct Book
{
    public string title;
    public string author;
    public string subject;
    public int book_id;
}

class Program
{
    static void Main()
    {
        Book book1;

        book1.title = "C# Programming";
        book1.author = "Nikhil";
        book1.subject = "Programming Tutorial";
        book1.book_id = 1001;

        Console.WriteLine("Book title: " + book1.title);
        Console.WriteLine("Book author: " + book1.author);
        Console.WriteLine("Book subject: " + book1.subject);
        Console.WriteLine("Book ID: " + book1.book_id);
    }
}
```

Output\:

```text
Book title: C# Programming
Book author: Nikhil
Book subject: Programming Tutorial
Book ID: 1001
```

Here, `Book` is a structure containing four fields.

We created a variable of that structure and assigned values to its fields.

### Class vs Structure

| Class | Structure |
|--------|--------|
| Reference type. | Value type. |
| Supports inheritance from another class. | Cannot inherit from another class or struct. |
| Can have a parameterless constructor. | Modern C\# also supports parameterless struct constructors. |
| Can be used for objects with identity and complex behavior. | Often used for small data values. |
| Can be assigned `null` by default. | A non-nullable struct variable cannot be `null` unless made nullable. |

**Important\:** Structures can contain fields, properties, constructors and methods. Do not write in your exam that structures can contain only data.

---

## 10\. Enumerations (Enums)

Your reference book starts the topic of **Enums** after structures.

An enumeration is a user-defined value type that consists of a set of named constants.

In simple words, an enum lets us define a fixed collection of related values.

For example, suppose we are developing a student management system. A student's academic status might be\:

- Active
- Graduated
- Suspended
- Inactive

Instead of using unexplained numbers, we can define an enum.

### Syntax

```csharp
enum EnumName
{
    Value1,
    Value2,
    Value3
}
```

### Example

```csharp
using System;

enum StudentStatus
{
    Active,
    Graduated,
    Suspended,
    Inactive
}

class Program
{
    static void Main()
    {
        StudentStatus status = StudentStatus.Active;

        Console.WriteLine(status);
    }
}
```

Output\:

```text
Active
```

By default, enum values are represented by integers starting from `0`\.

| Enum value | Default integer |
|--------|--------|
| Active | 0 |
| Graduated | 1 |
| Suspended | 2 |
| Inactive | 3 |

You can also assign specific integer values\:

```csharp
enum StudentStatus
{
    Active = 1,
    Graduated = 2,
    Suspended = 3,
    Inactive = 4
}
```

### Using enum with switch

```csharp
using System;

enum OrderStatus
{
    Pending,
    Processing,
    Completed,
    Cancelled
}

class Program
{
    static void Main()
    {
        OrderStatus status = OrderStatus.Completed;

        switch (status)
        {
            case OrderStatus.Pending:
                Console.WriteLine("Order is pending");
                break;

            case OrderStatus.Processing:
                Console.WriteLine("Order is processing");
                break;

            case OrderStatus.Completed:
                Console.WriteLine("Order completed");
                break;

            case OrderStatus.Cancelled:
                Console.WriteLine("Order cancelled");
                break;
        }
    }
}
```

Output\:

```text
Order completed
```

**Exam definition\:** An enumeration is a user-defined value type consisting of a set of named integral constants.

---

## 11\. Practical inheritance exercise

Try this complete program to combine inheritance, overriding and the `base` keyword.

```csharp
using System;

class Person
{
    public string Name { get; set; }

    public Person(string name)
    {
        Name = name;
    }

    public virtual void Display()
    {
        Console.WriteLine("Person name: " + Name);
    }
}

class Student : Person
{
    public int RollNo { get; set; }

    public Student(string name, int rollNo)
        : base(name)
    {
        RollNo = rollNo;
    }

    public override void Display()
    {
        base.Display();

        Console.WriteLine("Roll number: " + RollNo);
    }
}

class Program
{
    static void Main()
    {
        Student s1 = new Student("Ram", 101);

        s1.Display();
    }
}
```

Output\:

```text
Person name: Ram
Roll number: 101
```

This single program demonstrates\:

- Inheritance: `Student : Person`
- Constructor: `Student(string name, int rollNo)`
- Base constructor call: `: base(name)`
- Method overriding: `override`
- Base method call: `base.Display()`
- Properties: `Name` and `RollNo`

## 12\. Examination preparation

(High-priority questions)

1. Define inheritance. Explain its advantages.
2. Explain the different types of inheritance with diagrams.
3. What is the difference between a base class and a derived class?
4. Explain the use of the `base` keyword with examples.
5. What is method overriding? Explain with a C\# program.
6. Differentiate between method overriding and method hiding.
7. Does C\# support multiple inheritance? Explain.
8. What is a structure? Differentiate between class and structure.
9. What is an enumeration? Explain with an example.

## 13\. Quick revision

| Concept | Remember |
|--------|--------|
| Inheritance | Reusing base class features. |
| Base class | Parent class. |
| Derived class | Child class. |
| `:` | Inheritance syntax. |
| `base` | Accesses immediate base class members or constructor. |
| `virtual` | Allows a method to be overridden. |
| `override` | Replaces inherited virtual behavior. |
| `new` | Hides an inherited member. |
| `struct` | User-defined value type. |
| `enum` | Named integral constants. |

---

## Unit 1 progress

We've now covered the following topics\:

**Unit 1 - Language Preliminaries** (In progress)

Topics covered so far

Introduction to .NET and CLR

C\# program structure

Flow control statements

Access modifiers and methods

Method overloading

Arrays and multidimensional arrays

Strings and String class

OOP principles, classes and objects

Fields and properties

Constructors

Inheritance and base keyword

Method overriding and hiding

Structures and enumerations

**Next\:** We will continue with the remaining topics in Unit 1 by checking the next pages of your reference book, then move to Unit 2 - Introduction to ASP.NET.

Keep in mind that Unit 1 has a lot of material, so prioritize understanding the C\# concepts and practicing small programs rather than memorizing every line of code.

## Response:
11/28/2026, 11:31:06 AM · gpt-6

> **Inspecting Next Pages Source Files**
>
>
> ****
>
> 
>
> **Inspected source files and analyzed rendered pages 58–65**
>
> 
>
> Worked for 34s

# Day 1 - Unit 1: Abstract Classes and Sealed Classes in C\#

Your reference book moves from enumerations to **Abstract Classes** and **Sealed Classes**\. Both are related to inheritance, but they serve opposite purposes.

- An abstract class is designed to be inherited.
- A sealed class is designed to prevent further inheritance.

Let's understand both with practical C\# programs.

## 1\. Abstract Class

### 1.1 What is an abstract class?

An **abstract class** is a class declared using the `abstract` keyword. It cannot be used to create objects directly. It is generally designed to act as a base class for other classes.

It can contain\:

- Abstract methods (methods without implementation).
- Normal methods (methods with implementation).
- Fields and properties.
- Constructors and destructors.

**Syntax\:**

```csharp
abstract class Shape
{
    // Members of abstract class
}
```

### 1.2 What is an abstract method?

An abstract method is a method declared without a method body. The derived class must provide its implementation unless the derived class is also abstract.

Example\:

```csharp
abstract class Shape
{
    public abstract double Area();
}
```

Notice\:

```csharp
public abstract double Area();
```

There is no `{ }` method body. The implementation will be provided by a derived class.

### 1.3 Complete example from the reference book

The textbook uses an abstract `AreaClass` and a derived `Square` class to calculate the area of a square.

```csharp
using System;

abstract class AreaClass
{
    // Abstract method
    public abstract int Area();
}

class Square : AreaClass
{
    int side;

    // Constructor
    public Square(int n)
    {
        side = n;
    }

    // Implementing abstract method
    public override int Area()
    {
        return side * side;
    }
}

class Driver
{
    static void Main()
    {
        Square s = new Square(6);

        Console.WriteLine("Area = " + s.Area());
    }
}
```

Output\:

```text
Area = 36
```

Let's understand how it works\:

1. `AreaClass` is declared as an abstract class.
2. It declares an abstract method called `Area()`\.
3. `Square` inherits from `AreaClass`\.
4. `Square` implements the `Area()` method using `override`\.
5. The object `s` is created from the `Square` class.
6. The method calculates $6 \times 6 = 36$\.

### 1.4 Can an abstract class contain normal methods?

Yes. An abstract class can contain both abstract and non-abstract methods.

```csharp
using System;

abstract class Animal
{
    // Abstract method
    public abstract void MakeSound();

    // Normal method
    public void Sleep()
    {
        Console.WriteLine("Animal is sleeping");
    }
}

class Dog : Animal
{
    public override void MakeSound()
    {
        Console.WriteLine("Dog barks");
    }
}

class Program
{
    static void Main()
    {
        Dog d = new Dog();

        d.MakeSound();
        d.Sleep();
    }
}
```

Output\:

```text
Dog barks
Animal is sleeping
```

Here, `Dog` must implement `MakeSound()`, but it can directly use the inherited `Sleep()` method.

### 1.5 Important characteristics of abstract classes

According to your reference book\:

1. An abstract class cannot be instantiated directly.
2. It is generally used as a base class.
3. A derived class uses the `override` keyword to implement inherited abstract methods.
4. It can contain constructors and destructors.
5. It can contain both abstract and non-abstract methods.
6. It cannot be inherited by structures.
7. It does not support multiple inheritance through classes.
8. It cannot be declared `static`\.

**Important additional C\# clarification\:** A derived class must implement all inherited abstract members before it can be instantiated. Otherwise, the derived class must also be declared abstract.

### 1.6 Why do we need abstract classes?

Imagine developing an application that manages different shapes\:

- Circle
- Rectangle
- Square
- Triangle

Every shape has an area, but the calculation is different.

We can define a common abstract class\:

```csharp
abstract class Shape
{
    public abstract double Area();
}
```

Then each shape implements its own calculation.

This gives us a common structure without forcing every shape to use the same calculation.

---

## 2\. Sealed Class

### 2.1 What is a sealed class?

A **sealed class** is a class that cannot be inherited by another class.

It is declared using the `sealed` keyword.

In simple words\:

- An abstract class encourages inheritance.
- A sealed class prevents inheritance.

**Syntax\:**

```csharp
sealed class ClassName
{
    // Members
}
```

### 2.2 Example

```csharp
using System;

sealed class Bird
{
    public void Fly()
    {
        Console.WriteLine("Bird is flying");
    }
}

class Program
{
    static void Main()
    {
        Bird b = new Bird();

        b.Fly();
    }
}
```

Output\:

```text
Bird is flying
```

We can create objects of a sealed class normally.

However, we cannot inherit from it.

### 2.3 Example of an inheritance error

```csharp
class Bird
{
}

sealed class Test : Bird
{
}

// This is not allowed:
class Example : Test
{
}
```

This produces a compiler error because `Test` is sealed.

The compiler reports an error similar to\:

```text
CS0509: 'Example': cannot derive from sealed type 'Test'
```

### 2.4 Can a method be sealed?

Yes. C\# also allows a method to be declared `sealed`, but only when overriding an inherited virtual method.

A sealed override prevents further derived classes from overriding that method.

Example\:

```csharp
using System;

class Animal
{
    public virtual void Eat()
    {
        Console.WriteLine("Animal is eating");
    }
}

class Dog : Animal
{
    public sealed override void Eat()
    {
        Console.WriteLine("Dog is eating");
    }
}

class Puppy : Dog
{
    // Cannot override Eat() again.
}
```

`Puppy` can inherit from `Dog`, but it cannot override the sealed `Eat()` method.

---

## 3\. Difference Between Abstract Class and Sealed Class

This is an important theory question.

| Abstract class | Sealed class |
|--------|--------|
| Declared using `abstract`\. | Declared using `sealed`\. |
| Cannot be instantiated directly. | Can be instantiated. |
| Designed to be inherited. | Cannot be inherited. |
| Can contain abstract methods. | Cannot contain abstract methods. |
| Derived classes implement abstract members. | No derived class can extend it. |
| Used to provide a common base structure. | Used to prevent further inheritance. |

**Remember this for the exam**

# abstract

**Inheritance allowed**

Cannot directly create an object

# sealed

**Inheritance blocked**

Can create an object

---

## 4\. Practical example: Abstract class in a real application

Imagine you are developing an online shopping application. Different payment methods have different payment processes.

You can create an abstract `Payment` class\:

```csharp
using System;

abstract class Payment
{
    public abstract void Pay(double amount);
}

class Esewa : Payment
{
    public override void Pay(double amount)
    {
        Console.WriteLine(
            $"Paid Rs. {amount} using eSewa");
    }
}

class Khalti : Payment
{
    public override void Pay(double amount)
    {
        Console.WriteLine(
            $"Paid Rs. {amount} using Khalti");
    }
}

class Program
{
    static void Main()
    {
        Payment p1 = new Esewa();
        Payment p2 = new Khalti();

        p1.Pay(1500);
        p2.Pay(2000);
    }
}
```

Output\:

```text
Paid Rs. 1500 using eSewa
Paid Rs. 2000 using Khalti
```

This example combines\:

- Abstract classes.
- Abstract methods.
- Inheritance.
- Method overriding.
- Runtime polymorphism.

It also shows why abstract classes are useful in software development.

---

## 5\. Examination preparation

(High priority)

1. What is an abstract class? Explain with a suitable C\# program.
2. What is an abstract method? How is it implemented in a derived class?
3. Explain the characteristics of abstract classes.
4. Can an abstract class contain normal methods and constructors? Explain.
5. What is a sealed class? Explain with an example.
6. What happens if we try to inherit a sealed class?
7. Differentiate between abstract and sealed classes.
8. Explain the use of the `abstract`, `override` and `sealed` keywords.

### Quick revision

| Keyword | Purpose |
|--------|--------|
| `abstract` | Declares an abstract class or method. |
| `override` | Implements or replaces an inherited virtual/abstract method. |
| `sealed` | Prevents class inheritance or further method overriding. |
| `virtual` | Allows a method to be overridden. |

---

## 6\. Next topic: Interfaces in C\#

(Next in your reference book)

Your reference book introduces **Interface** immediately after Sealed Class.

We will cover\:

1. What is an interface?
2. Interface syntax and declaration.
3. Implementing an interface in a class.
4. Multiple interface implementation.
5. Interface vs abstract class.
6. Practical examples and examination questions.

Interfaces are especially important because they allow C\# to achieve multiple inheritance of type, which ordinary classes do not support.

## Response:
11/28/2026, 11:32:37 AM · gpt-6

> **Listing Recent Contact Files**
>
>
> **Rendered and analyzed recent contact PDF pages 61-68**
>
> 
>
> Worked for 32s

# Day 1 - Unit 1: Interfaces in C\#

We have reached the **Interface** section of your reference book (printed pages 51-52).

Interfaces are particularly important in C\# because they allow a class to implement multiple interfaces, even though C\# does not support inheriting from multiple classes.

## 1\. What is an interface?

An **interface** in C\# is a blueprint that defines a contract that a class or structure must implement.

It specifies what members a class must provide, but traditionally does not provide their implementation.

In simple words\:

An interface tells a class **what it must do**, but not necessarily **how it must do it**\.

For example, imagine you are developing a payment system. Different payment services such as eSewa and Khalti have different payment implementations, but both must provide a payment operation.

We can define a common interface for them.

### Syntax

Your reference book uses this syntax\:

```csharp
interface InterfaceName
{
    // Method declarations
}
```

Example\:

```csharp
interface IPayment
{
    void Pay();
}
```

Here\:

- `interface` is the keyword used to declare an interface.
- `IPayment` is the interface name.
- `Pay()` is a method declaration.
- The method has no implementation in this traditional interface style.

**Naming convention\:** C\# developers commonly begin interface names with `I`, such as `IPayment`, `IStudent` and `ITransaction`\.

---

## 2\. Implementing an interface

A class implements an interface using the colon (`:`\) symbol.

**Syntax\:**

```csharp
class ClassName : InterfaceName
{
    // Implementation of interface members
}
```

Let's understand with a simple example.

```csharp
using System;

interface IAnimal
{
    void MakeSound();
}

class Dog : IAnimal
{
    public void MakeSound()
    {
        Console.WriteLine("Dog barks");
    }
}

class Program
{
    static void Main()
    {
        Dog d = new Dog();

        d.MakeSound();
    }
}
```

Output\:

```text
Dog barks
```

### How does this program work?

1. We declare an interface named `IAnimal`\.
2. It contains a method called `MakeSound()`\.
3. The `Dog` class implements the `IAnimal` interface.
4. The `Dog` class provides the implementation of `MakeSound()`\.
5. We create a `Dog` object and call its method.

Notice this statement\:

```csharp
class Dog : IAnimal
```

It means that `Dog` promises to implement the required members of `IAnimal`\.

**Important\:** In the traditional interface model used in your textbook, the implementing method must be `public`\. Otherwise, the class will not correctly implement the interface.

---

## 3\. Multiple interface implementation

(Very important for exams)

One of the most important features of interfaces is that a single class can implement multiple interfaces.

Remember\:

- C\# does not allow a class to inherit from multiple classes.
- C\# allows a class to implement multiple interfaces.

### Example

Suppose we have two interfaces\:

- `IPrinter`
- `IScanner`

A machine can perform both printing and scanning.

```csharp
using System;

interface IPrinter
{
    void Print();
}

interface IScanner
{
    void Scan();
}

class Machine : IPrinter, IScanner
{
    public void Print()
    {
        Console.WriteLine("Printing document...");
    }

    public void Scan()
    {
        Console.WriteLine("Scanning document...");
    }
}

class Program
{
    static void Main()
    {
        Machine m = new Machine();

        m.Print();
        m.Scan();
    }
}
```

Output\:

```text
Printing document...
Scanning document...
```

Look carefully at\:

```csharp
class Machine : IPrinter, IScanner
```

The `Machine` class implements two interfaces.

It must provide implementations for both `Print()` and `Scan()`\.

**Visual understanding**

**IPrinter**

Print()

**IScanner**

Scan()

Both interfaces implemented by

**Machine class**

Print() + Scan()

---

## 4\. Interface with properties

Interfaces can also declare properties.

Example\:

```csharp
using System;

interface IStudent
{
    string Name { get; set; }

    void Display();
}

class Student : IStudent
{
    public string Name { get; set; }

    public void Display()
    {
        Console.WriteLine("Student name: " + Name);
    }
}

class Program
{
    static void Main()
    {
        Student s = new Student();

        s.Name = "Ram";
        s.Display();
    }
}
```

Output\:

```text
Student name: Ram
```

The interface defines the property contract, and the class implements it.

---

## 5\. Interface example from your reference book: Transaction

Your reference book provides a practical example using an `ITransactions` interface.

It declares two methods\:

- `showTransaction()`
- `getAmount()`

A `Transaction` class implements these methods.

Here is a clean, runnable version of the same example\:

```csharp
using System;

interface ITransactions
{
    void ShowTransaction();

    double GetAmount();
}

class Transaction : ITransactions
{
    private string code;
    private string date;
    private double amount;

    public Transaction(string c, string d, double a)
    {
        code = c;
        date = d;
        amount = a;
    }

    public double GetAmount()
    {
        return amount;
    }

    public void ShowTransaction()
    {
        Console.WriteLine("Transaction: {0}", code);
        Console.WriteLine("Date: {0}", date);
        Console.WriteLine("Amount: {0}", GetAmount());
    }
}

class Program
{
    static void Main()
    {
        Transaction t1 = new Transaction(
            "001", "8/10/2012", 78900.00);

        Transaction t2 = new Transaction(
            "002", "9/10/2012", 451900.00);

        t1.ShowTransaction();
        Console.WriteLine();

        t2.ShowTransaction();
    }
}
```

Output\:

```text
Transaction: 001
Date: 8/10/2012
Amount: 78900

Transaction: 002
Date: 9/10/2012
Amount: 451900
```

This example demonstrates how an interface defines the required operations while the implementing class contains the actual code.

---

## 6\. Interface vs Abstract Class

(Important theory question)

Both interfaces and abstract classes are used to achieve abstraction, but they are different.

| Interface | Abstract class |
|--------|--------|
| Declared using `interface`\. | Declared using `abstract class`\. |
| A class can implement multiple interfaces. | A class can inherit only one base class. |
| Cannot be instantiated directly. | Cannot be instantiated directly. |
| Traditionally declares abstract members without implementation. | Can contain abstract and implemented methods. |
| Cannot have instance constructors. | Can have constructors. |
| Used to define a contract. | Used to provide a common base and shared functionality. |
| Implemented using `:`\. | Inherited using `:`\. |

**Easy way to understand\:**

- Interface = A contract that a class agrees to follow.
- Abstract class = A common base class that can provide shared code and require derived classes to implement certain methods.

### Real-world example

Imagine you are building a web application using ASP.NET Core.

You might have\:

```csharp
interface IUserRepository
{
    void AddUser(string name);
    void DeleteUser(int id);
}
```

You can then implement this interface using different classes\:

```csharp
class SqlUserRepository : IUserRepository
{
    public void AddUser(string name)
    {
        Console.WriteLine("Adding user to SQL database");
    }

    public void DeleteUser(int id)
    {
        Console.WriteLine("Deleting user from SQL database");
    }
}
```

Later, you could create another implementation using a different database without changing the code that depends on the interface.

This is a very common design technique in ASP.NET Core.

---

## 7\. Important characteristics of interfaces

For your examination, remember these points\:

1. An interface is a blueprint or contract for a class.
2. It is declared using the `interface` keyword.
3. Interfaces cannot be instantiated directly.
4. A class or structure can implement an interface.
5. Traditionally, interface methods are declared without implementation.
6. The implementing class must provide the required member implementations.
7. A class can implement multiple interfaces.
8. Interfaces help achieve abstraction and loose coupling.

**Modern C\# clarification\:** Your textbook presents the traditional interface model. Modern C\# also supports features such as default interface methods, static abstract interface members and private interface methods. For your exam, prioritize the traditional model unless your teacher specifically covers modern additions.

---

## 8\. Practical work on Arch Linux

Create a separate project\:

```bash
cd ~/Desktop/c_sharp

mkdir -p 01_DataTypes/Interfaces

cd 01_DataTypes/Interfaces

dotnet new console
```

Practice these three examples\:

1. One class implementing one interface.
2. One class implementing two interfaces.
3. Transaction example from your reference book.

Run\:

```bash
dotnet run
```

---

## 9\. Examination questions

These are the questions I recommend preparing\:

1. What is an interface in C\#? Explain with an example.
2. Explain how an interface is implemented in a class.
3. Explain multiple interface implementation with a suitable program.
4. Differentiate between interface and abstract class.
5. How does C\# support multiple inheritance using interfaces?
6. Explain the advantages of interfaces.
7. Write a C\# program to implement an interface containing two methods.

### Quick quiz

**Interface practice** (/5 answered)

---

## Next topic: Polymorphism in C\#

We have completed the Interface section of Unit 1.

The next section of your reference book is **Applying Polymorphism in Code Extensibility**, covering\:

1. What is polymorphism?
2. Static polymorphism.
3. Function/method overloading.
4. Dynamic polymorphism.
5. Abstract classes and runtime behavior.

After that, the book moves into exception handling (`try`, `catch` and `finally`\).

## Response:
11/28/2026, 3:00:23 PM · gpt-6

> ****
>
> 
>
> **Inspecting ZIP Contents for Unit 1**
>
>
> **Inspected Unit 1 ZIP contents and analyzed rendered PDF pages 62-63**
>
> 
>
> Worked for 1m 45s

# Unit 1 - Language Preliminaries

## Lesson: Polymorphism in C\#

We have reached **Polymorphism**, one of the four main pillars of Object-Oriented Programming (OOP).

The reference book explains two types\:

1. **Static Polymorphism** - achieved through function overloading.
2. **Dynamic Polymorphism** - demonstrated using abstract classes and methods.

Let's understand both with simple examples.

## 1\. What is polymorphism?

**Definition\:** Polymorphism means *having many forms*\. In object-oriented programming, it allows the same function or interface to behave differently in different situations.

For example, imagine a `Print()` method\:

- When you give it an integer, it prints an integer.
- When you give it a decimal number, it prints a decimal.
- When you give it a string, it prints text.

The method name is the same, but its behavior depends on the input.

The book divides polymorphism into two types\:

| Static polymorphism | Dynamic polymorphism |
|--------|--------|
| Decided at compile time | Decided at runtime |
| Also called early binding or static binding | Also called dynamic binding |
| Example: method overloading | Example: method overriding using inheritance |

## 2\. Static polymorphism

**Definition\:** Static polymorphism is a type of polymorphism in which the method to be executed is determined at compile time.

The book also calls the mechanism of linking a function with an object during compile time **early binding** or **static binding**\.

In C\#, method overloading is one technique used to implement static polymorphism.

### Method overloading

Method overloading means defining multiple methods with the same name in the same scope, but with different parameter lists.

The parameters must differ by\:

- Number of parameters, or
- Types of parameters, or
- Order of parameter types.

**Important\:** You cannot overload methods by changing only their return type.

### Example from the reference-book concept

```csharp
using System;

class PrintData
{
    void Print(int i)
    {
        Console.WriteLine("Printing int: " + i);
    }

    void Print(double f)
    {
        Console.WriteLine("Printing float: " + f);
    }

    void Print(string s)
    {
        Console.WriteLine("Printing string: " + s);
    }

    static void Main(string[] args)
    {
        PrintData p = new PrintData();

        p.Print(5);
        p.Print(500.263);
        p.Print("Hello C#");
    }
}
```

**Output\:**

```text
Printing int: 5
Printing float: 500.263
Printing string: Hello C#
```

### How does it work?

When the compiler sees\:

```csharp
p.Print(5);
```

It selects `Print(int)` because `5` is an integer.

When it sees\:

```csharp
p.Print(500.263);
```

It selects `Print(double)` because the value is a decimal number of type `double`\.

And\:

```csharp
p.Print("Hello C#");
```

Selects `Print(string)`\.

The compiler selects the appropriate method based on the arguments. That is why it is called static polymorphism.

## 3\. Dynamic polymorphism

**Definition\:** Dynamic polymorphism is a type of polymorphism in which the method to be executed is determined at runtime.

The reference book demonstrates dynamic polymorphism using **abstract classes and abstract methods**\.

### First, understand abstract classes

An abstract class is a class declared using the `abstract` keyword.

Important rules from the book\:

1. You cannot create an object directly from an abstract class.
2. You cannot declare an abstract method outside an abstract class.
3. A sealed class cannot be inherited, so an abstract class cannot also be sealed.
4. Abstract methods must be implemented by a non-abstract derived class.

### Example: Shape and Rectangle

Imagine we are developing a program that calculates the area of different shapes.

Every shape has an area, but the calculation is different for each shape.

- Rectangle: length × width
- Circle: π × radius × radius

We can define a common abstract class called `Shape`, and let each derived class implement its own area calculation.

**Code\:**

```csharp
using System;

abstract class Shape
{
    public abstract double Area();
}

class Rectangle : Shape
{
    private double length;
    private double width;

    public Rectangle(double length, double width)
    {
        this.length = length;
        this.width = width;
    }

    public override double Area()
    {
        Console.WriteLine("Rectangle class area:");
        return length * width;
    }
}

class Circle : Shape
{
    private double radius;

    public Circle(double radius)
    {
        this.radius = radius;
    }

    public override double Area()
    {
        Console.WriteLine("Circle class area:");
        return Math.PI * radius * radius;
    }
}

class Program
{
    static void Main()
    {
        Shape shape;

        shape = new Rectangle(10, 7);
        Console.WriteLine("Area: " + shape.Area());

        shape = new Circle(5);
        Console.WriteLine("Area: " + shape.Area());
    }
}
```

**Output\:**

```text
Rectangle class area:
Area: 70

Circle class area:
Area: 78.53981633974483
```

### Understand the important lines

**1\. Abstract class**

```csharp
abstract class Shape
{
    public abstract double Area();
}
```

- `abstract class Shape` declares an abstract class.
- `Area()` is an abstract method.
- It has no method body.
- It defines what derived classes must provide.

**2\. Inheritance**

```csharp
class Rectangle : Shape
```

Rectangle inherits from Shape.

**3\. Method implementation**

```csharp
public override double Area()
{
    return length * width;
}
```

Rectangle provides its own implementation of `Area()`\.

**4\. Runtime polymorphism**

```csharp
Shape shape;

shape = new Rectangle(10, 7);
Console.WriteLine(shape.Area());
```

Notice something important: the variable's type is `Shape`, but the actual object is `Rectangle`\.

At runtime, C\# executes the `Rectangle` implementation of `Area()`\.

The same variable can refer to a Circle object later, and then the Circle implementation executes.

That is dynamic polymorphism.

## 4\. Static vs Dynamic polymorphism

| Basis | Static polymorphism | Dynamic polymorphism |
|--------|--------|--------|
| Binding | Early binding | Late binding |
| Decision | Compile time | Runtime |
| Common technique | Method overloading | Method overriding |
| Inheritance required? | No | Usually yes |
| Method selection | Based on parameter list | Based on actual object type |
| Performance | Generally less runtime dispatch overhead | Uses runtime dispatch |

**Remember this simple difference\:**

- Static: Same method name, different parameters.
- Dynamic: Same method signature, different implementations in derived classes.

## 5\. Run the program on Arch Linux

Create a console project\:

```bash
dotnet new console -n PolymorphismDemo
cd PolymorphismDemo
```

Open the project in VS Code\:

```bash
code .
```

Replace the content of `Program.cs` with the Shape example above.

Run it\:

```bash
dotnet run
```

## 6\. Important examination questions

(High priority)

**Q1. Define polymorphism. Explain its types.**

Polymorphism means having many forms. It is an important feature of object-oriented programming that allows the same method or interface to behave differently.

Its two types are\:

1. Static polymorphism: The method is selected at compile time. Method overloading is an example.
2. Dynamic polymorphism: The method implementation is selected at runtime. Method overriding using inheritance is an example.

**Q2. What is static polymorphism?**

Static polymorphism is a type of polymorphism in which the method to be executed is determined at compile time. It is also known as early binding. Method overloading is used to achieve it in C\#.

**Q3. What is dynamic polymorphism?**

Dynamic polymorphism is a type of polymorphism in which the method to be executed is determined at runtime. It can be implemented using method overriding, abstract classes, and virtual methods.

**Q4. Can a class instantiate an abstract class?**

No. An abstract class cannot be instantiated directly. However, we can create an object of its derived class.

**Q5. Can methods be overloaded only by changing their return type?**

No. The parameter list must differ. Changing only the return type does not create a valid overload.

## 7\. Quick revision

- Polymorphism = many forms.
- Static polymorphism = compile-time decision.
- Dynamic polymorphism = runtime decision.
- Method overloading = static polymorphism.
- Abstract class = cannot be instantiated directly.
- Abstract method = method without an implementation in the abstract class.
- `override` \= provides a derived-class implementation of an inherited virtual or abstract method.

## 8\. Check your understanding

**Polymorphism mini quiz** (/5 answered)

[Check answers]

---

**Next lesson: Exception Handling in C\#**

We'll cover `try`, `catch`, `finally`, multiple catch blocks, and how to handle uncaught exceptions, following the next section of your reference book.

## Response:
11/28/2026, 3:26:17 PM · gpt-6

> ****
>
> 
>
> **Inspecting Attachment Files in /mnt/data**
>
>
> **Inspected attachments, located NCC pages, and analyzed rendered PDF images**
>
> 
>
> Worked for 2m 7s

# Unit 1 - Language Preliminaries

## Lesson: Exception Handling in C\#

The next topic in your reference book is **Try Statements and Exceptions**\.

### 1\. What is exception handling?

**Definition\:** Exception handling in C\# is a mechanism used to detect and handle runtime errors in a program.

An **exception** is an abnormal event that occurs while a program is executing. It may happen because of\:

- Invalid user input.
- Division by zero.
- Accessing an invalid array index.
- Trying to open a file that does not exist.
- Database or network errors.

For example, consider this code\:

```csharp
int a = 10;
int b = 0;

int result = a / b;

Console.WriteLine(result);
```

This causes a `DivideByZeroException`\. The program cannot complete the division normally.

Without proper handling, an unhandled exception can terminate the program.

**Why do we need exception handling?**

It allows a program to respond to errors gracefully instead of unexpectedly stopping. We can display a useful message, recover when possible, or perform cleanup operations.

### 2\. The three keywords: try, catch and finally

Your reference book introduces three C\# keywords\:

| Keyword | Purpose |
|--------|--------|
| `try` | Contains statements that might cause an exception. |
| `catch` | Handles an exception if one occurs. |
| `finally` | Contains cleanup code that should execute whether an exception occurs or not. |

The general syntax is\:

```csharp
try
{
    // Statements that might cause an exception
}
catch (Exception ex)
{
    // Statements for handling the exception
}
finally
{
    // Cleanup code
}
```

**How it works\:**

1. C\# executes the statements inside `try`\.
2. If an exception occurs, control transfers to a matching `catch` block.
3. After the `catch` block, the `finally` block executes.
4. If no exception occurs, `catch` is skipped and `finally` executes.

The book also notes that `catch` and `finally` are optional individually, but a `try` block must be followed by at least one of them.

## 3\. Example: Handling an exception

Your reference book demonstrates division by zero using `DivideByZeroException`\.

Let's understand a similar program\:

```csharp
using System;

class Program
{
    static void Main()
    {
        int x = 0;
        int div = 0;

        try
        {
            div = 100 / x;
            Console.WriteLine("This line is not executed");
        }
        catch (DivideByZeroException)
        {
            Console.WriteLine("Exception occurred");
        }

        Console.WriteLine($"Result is {div}");
    }
}
```

**Output\:**

```text
Exception occurred
Result is 0
```

### Step-by-step explanation

1. `x` is initialized to zero.
2. C\# enters the `try` block.
3. It attempts `100 / x`\.
4. Division by zero causes a `DivideByZeroException`\.
5. The remaining statements inside `try` are skipped.
6. The matching `catch` block executes.
7. After exception handling, the program continues with the next statement.

Notice that `div` remains zero because the division never succeeded.

**Important\:** The program does not terminate unexpectedly because we handled the exception.

## 4\. The finally block

The `finally` block contains statements that are executed whether an exception occurs or not, provided normal exception handling and program control flow continue.

It is commonly used for cleanup operations, such as\:

- Closing files.
- Releasing resources.
- Closing database connections.

### Example

```csharp
using System;

class Program
{
    static void Main()
    {
        int x = 0;
        int div = 0;

        try
        {
            div = 100 / x;
            Console.WriteLine("Not executed");
        }
        catch (DivideByZeroException)
        {
            Console.WriteLine("Exception occurred");
        }
        finally
        {
            Console.WriteLine("Finally Block");
        }

        Console.WriteLine($"Result is {div}");
    }
}
```

**Output\:**

```text
Exception occurred
Finally Block
Result is 0
```

Even though an exception occurred, the `finally` block executed.

### What if there is no exception?

Consider this variation\:

```csharp
try
{
    int result = 100 / 5;
    Console.WriteLine(result);
}
catch (DivideByZeroException)
{
    Console.WriteLine("Exception occurred");
}
finally
{
    Console.WriteLine("Finally Block");
}
```

**Output\:**

```text
20
Finally Block
```

Here, no exception occurs, so the `catch` block is skipped. The `finally` block still executes.

### Can we use try without catch?

Yes. C\# allows a `try` block followed by only a `finally` block.

```csharp
try
{
    Console.WriteLine("Inside try");
}
finally
{
    Console.WriteLine("Inside finally");
}
```

**Output\:**

```text
Inside try
Inside finally
```

The reference book specifically mentions that the `catch` block is optional. However, a `try` block must have at least one `catch` or `finally` block.

## 5\. Uncaught exceptions

**Definition\:** An uncaught exception is an exception that is not handled by an appropriate `catch` block.

Consider\:

```csharp
using System;

class Program
{
    static void Main()
    {
        int x = 0;

        int div = 100 / x;

        Console.WriteLine(div);
    }
}
```

This program compiles, but when executed, it throws a `DivideByZeroException`\.

If no suitable `catch` block is found, the .NET runtime's default exception-handling mechanism terminates the program.

### Exception propagation

The reference book explains that an exception can propagate to a higher execution context in search of an appropriate `catch` block.

For example\:

```text
Method A
   |
   v
Method B
   |
   v
Method C
   |
   v
Exception occurs
   |
   v
Search for matching catch block
   |
   +---- Found ----> Handle exception
   |
   +---- Not found -> Program terminates
```

This process is called **exception propagation**\.

## 6\. Multiple catch blocks

A single `try` block can produce different types of exceptions.

We can use multiple `catch` blocks to handle different exceptions separately.

**Definition\:** Multiple catch blocks allow a program to handle different types of exceptions using separate catch blocks.

### Example

```csharp
using System;

class Program
{
    static void Main()
    {
        int x = 0;
        int div = 0;

        try
        {
            div = 100 / x;
            Console.WriteLine("Not executed");
        }
        catch (DivideByZeroException)
        {
            Console.WriteLine("DivideByZeroException");
        }
        catch (Exception)
        {
            Console.WriteLine("General Exception");
        }
        finally
        {
            Console.WriteLine("Finally Block");
        }
    }
}
```

**Output\:**

```text
DivideByZeroException
Finally Block
```

### Why are there two catch blocks?

The first block handles a specific exception\:

```csharp
catch (DivideByZeroException)
```

The second block handles general exceptions\:

```csharp
catch (Exception)
```

`Exception` is the base class for standard .NET exceptions.

**Very important examination rule\:**

Always place specific exception handlers before general exception handlers.

Correct\:

```csharp
catch (DivideByZeroException)
{
    // Specific exception
}
catch (Exception)
{
    // General exception
}
```

Incorrect\:

```csharp
catch (Exception)
{
    // General exception
}
catch (DivideByZeroException)
{
    // Unreachable catch block
}
```

The second example causes a compilation error because the general handler already catches the exception that the specific handler would handle.

## 7\. Catching all exceptions

Your reference book explains two ways of catching all exceptions.

### Method 1: Using catch without parameters

```csharp
try
{
    int x = 0;
    int result = 100 / x;
}
catch
{
    Console.WriteLine("Exception occurred");
}
```

This catches exceptions without specifying their type.

### Method 2: Using the Exception class

```csharp
try
{
    int x = 0;
    int result = 100 / x;
}
catch (Exception ex)
{
    Console.WriteLine("Exception occurred");
    Console.WriteLine(ex.Message);
}
```

Here\:

- `Exception` is the general exception class.
- `ex` is an object containing information about the exception.
- `ex.Message` gives a description of the error.

**Which one should you use?**

For practical development, prefer catching specific exceptions whenever possible. Catching every exception without knowing its type can hide programming errors.

## 8\. Common exception classes in C\#

Some commonly encountered .NET exceptions are\:

| Exception | Meaning |
|--------|--------|
| `DivideByZeroException` | Division by zero |
| `NullReferenceException` | Accessing a member through a null reference |
| `IndexOutOfRangeException` | Accessing an invalid array index |
| `FormatException` | Invalid data format |
| `FileNotFoundException` | Requested file does not exist |
| `ArgumentException` | Invalid argument passed to a method |
| `InvalidOperationException` | Operation is invalid for the object's current state |

The reference book also mentions that programmers can create their own exception classes by inheriting from `Exception` or one of its derived exception classes.

## 9\. Modern .NET practical example

Let's build a small program that accepts two numbers from the user and handles invalid input and division by zero.

```csharp
using System;

class Program
{
    static void Main()
    {
        try
        {
            Console.Write("Enter first number: ");
            int a = Convert.ToInt32(Console.ReadLine());

            Console.Write("Enter second number: ");
            int b = Convert.ToInt32(Console.ReadLine());

            int result = a / b;

            Console.WriteLine($"Result: {result}");
        }
        catch (FormatException)
        {
            Console.WriteLine("Please enter valid numbers.");
        }
        catch (DivideByZeroException)
        {
            Console.WriteLine("Cannot divide by zero.");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Unexpected error: {ex.Message}");
        }
        finally
        {
            Console.WriteLine("Program execution completed.");
        }
    }
}
```

For example, if the user enters `10` and `0`\:

```text
Enter first number: 10
Enter second number: 0
Cannot divide by zero.
Program execution completed.
```

This example combines multiple catch blocks and finally.

You can run it on Arch Linux\:

```bash
dotnet new console -n ExceptionDemo
cd ExceptionDemo
code .
dotnet run
```

---

## 10\. Important examination questions

(High priority)

**Q1. What is exception handling? Why is it needed?**

Exception handling is a mechanism used to detect and handle runtime errors in a program. It prevents unexpected termination and allows the program to handle errors gracefully.

**Q2. Explain try, catch and finally.**

- `try`\: Contains statements that may cause exceptions.
- `catch`\: Handles exceptions thrown inside the try block.
- `finally`\: Executes cleanup code whether an exception occurs or not, under normal program execution.

**Q3. What is an uncaught exception?**

An uncaught exception is an exception that is not handled by a suitable catch block. It can cause the .NET runtime to terminate the program.

**Q4. What are multiple catch blocks?**

Multiple catch blocks are used after a single try block to handle different types of exceptions separately. Specific catch blocks must be placed before general catch blocks.

**Q5. How can we catch all exceptions?**

We can use either\:

```csharp
catch
{
    // Handle exception
}
```

Or\:

```csharp
catch (Exception ex)
{
    // Handle exception
}
```

**Q6. Is finally executed when no exception occurs?**

Yes. The finally block executes even if no exception occurs, provided normal control flow continues.

## 11\. Quick revision table

| Concept | Remember |
|--------|--------|
| Exception | Runtime abnormal event |
| `try` | Code that may cause exception |
| `catch` | Handles exception |
| `finally` | Cleanup code |
| Uncaught exception | Not handled by catch |
| Multiple catch | Handles different exception types |
| `Exception` | Base exception class |
| `ex.Message` | Error description |
| Exception propagation | Searching higher execution contexts for a handler |

## 12\. Quick quiz

**Test your understanding**

[Check answers]

---

## Unit 1 progress

We have now covered the main topics through exception handling, including OOP, interfaces, polymorphism and exceptions.

**Next\:** We'll check the remaining Unit 1 reference-book content before moving to Unit 2 - Introduction to ASP.NET. This way, we don't accidentally skip any syllabus topics.

## Response:
11/28/2026, 3:46:36 PM · gpt-6

> **Checking source files for Unit 1 PDF**
>
>
> ****
>
> 
>
> **Rendering Pages 69–101 for Syllabus Review**
>
>
> **Reviewed Unit 1 source files and rendered pages 69–101 for syllabus analysis**
>
> 
>
> Worked for 1m 29s

We’ve finished the main OOP and exception-handling topics, but the reference book continues with more C\# material. I’m checking those remaining pages so we can complete Unit 1 in the book’s order before moving to ASP.NET.

## Unit 1 - Remaining C\# topics

The next sections in your reference book are **Partial Classes**, followed by **Delegates and Events**\. These are useful because ASP.NET projects use partial classes, while delegates are an important foundation for events, callbacks and modern C\# features.

### 1\. Partial Classes

**Definition\:** A partial class allows the definition of a single class to be split across two or more source files. During compilation, C\# combines all parts into one class.

**Why use partial classes?**

- Organize large classes into separate files.
- Allow multiple developers to work on different parts of a class.
- Keep automatically generated code separate from manually written code.

**Syntax\:**

```csharp
public partial class Student
{
    public string Name { get; set; }
}
```

Another file can contain the other part\:

```csharp
public partial class Student
{
    public int Age { get; set; }

    public void Display()
    {
        Console.WriteLine($"{Name}, {Age}");
    }
}
```

Both declarations combine into one `Student` class. They must have the same class name and namespace, and each declaration must use the `partial` keyword.

**Try it on your computer\:** Create two files in the same project.

`Student.Part1.cs`

```csharp
public partial class Student
{
    public string Name { get; set; } = "";
}
```

`Student.Part2.cs`

```csharp
public partial class Student
{
    public int Age { get; set; }

    public void Display()
    {
        Console.WriteLine($"Name: {Name}");
        Console.WriteLine($"Age: {Age}");
    }
}
```

`Program.cs`

```csharp
Student student = new Student
{
    Name = "Ram",
    Age = 22
};

student.Display();
```

Run it\:

```bash
dotnet run
```

Output\:

```text
Name: Ram
Age: 22
```

**Remember\:** A partial class is still one class, not two separate classes.

### 2\. Delegates

**Definition\:** A delegate is a type that holds a reference to a method. It allows a method to be called through the delegate.

Think of a delegate as a variable that can store a method instead of storing an ordinary value.

**Why use delegates?**

- To pass methods as arguments.
- To decide at runtime which method should be called.
- To support event handling and callback mechanisms.

**Declaration syntax\:**

```csharp
delegate returnType DelegateName(parameterList);
```

For example\:

```csharp
delegate void Operation(int a, int b);
```

This delegate can refer to methods that\:

- Return `void`\.
- Accept two `int` parameters.

The method's parameter types and return type must match the delegate signature.

**Complete example\:**

```csharp
using System;

delegate void Operation(int a, int b);

class Program
{
    static void Add(int a, int b)
    {
        Console.WriteLine($"Sum: {a + b}");
    }

    static void Subtract(int a, int b)
    {
        Console.WriteLine($"Difference: {a - b}");
    }

    static void Main()
    {
        Operation op = Add;
        op(20, 10);

        op = Subtract;
        op(20, 10);
    }
}
```

Output\:

```text
Sum: 30
Difference: 10
```

Explanation\:

1. `Operation` defines the delegate type.
2. `Add` and `Subtract` match its signature.
3. `op = Add` stores a reference to the `Add` method.
4. `op(20, 10)` invokes that method.
5. We can assign another matching method to the same delegate variable.

### 3\. Multicast Delegates

A multicast delegate can refer to more than one method. When invoked, all methods in its invocation list are called in order.

The reference book describes\:

- `+` or `+=` to add methods.
- `-` or `-=` to remove methods.
- Methods are invoked in the order they were added.

Example\:

```csharp
using System;

delegate void Notify();

class Program
{
    static void Welcome()
    {
        Console.WriteLine("Welcome!");
    }

    static void Goodbye()
    {
        Console.WriteLine("Goodbye!");
    }

    static void Main()
    {
        Notify message = Welcome;
        message += Goodbye;

        message();
    }
}
```

Output\:

```text
Welcome!
Goodbye!
```

**Important exam point\:** The book notes that multicast delegates are generally used with `void` return types. If a multicast delegate has a return value, the final invoked method's return value is returned.

### 4\. Delegates and Events

The book introduces delegates as a way to determine which method is called when an event is triggered.

An **event** is a notification that something has happened. For example\:

- A button is clicked.
- A file finishes downloading.
- A user submits a form.

A delegate specifies the method signature that can handle the notification. An event uses that delegate to notify subscribed methods.

Simple example\:

```csharp
using System;

class Button
{
    public event Action? Clicked;

    public void Click()
    {
        Console.WriteLine("Button was clicked.");
        Clicked?.Invoke();
    }
}

class Program
{
    static void ShowMessage()
    {
        Console.WriteLine("Event handler executed!");
    }

    static void Main()
    {
        Button button = new Button();

        button.Clicked += ShowMessage;

        button.Click();
    }
}
```

Output\:

```text
Button was clicked.
Event handler executed!
```

Here\:

- `Clicked` is an event.
- `ShowMessage` is the event handler.
- `+=` subscribes the handler.
- `Invoke()` raises the event.

Modern C\# note: `Action` is a built-in delegate type. The book's earlier examples declare their own delegate types.

### Exam-focused revision

| Topic | Key point to remember |
|--------|--------|
| Partial class | Splits one class across multiple files |
| Delegate | Holds a reference to a method |
| Delegate signature | Return type and parameter list must match |
| Multicast delegate | Calls multiple methods through one delegate |
| Event | Notifies subscribers when something happens |
| `+=` | Adds a method or subscribes an event handler |
| `-=` | Removes a method or unsubscribes an event handler |

**Likely exam questions**

1. What is a partial class? Explain with an example.
2. Define delegate. Explain its declaration and invocation.
3. What is a multicast delegate? Explain with an example.
4. Differentiate between delegates and events.
5. Explain how delegates are used in event handling.

**Next in the reference book\:** Collections - including `ArrayList` and `Hashtable`, followed by C\# I/O classes and file handling.

## Response:
11/28/2026, 6:11:30 PM · gpt-6

> **Checking PDF and file metadata**
>
>
> ****
>
> 
>
> **Inspected textbook PDF metadata, matching files, and pages 69–86**
>
> 
>
> Worked for 1m 31s

## Unit 1 - Collections and Generics

Your reference book introduces **Collections** after delegates and indexers. This topic is important because collections allow us to store and manage groups of objects more flexibly than ordinary arrays.

### 1\. What is a Collection?

A **collection** is a class used to store, retrieve, and manage a group of related objects.

You already know arrays\:

```csharp
int[] numbers = { 10, 20, 30 };
```

An array has a fixed size after it is created. Collections provide more flexible ways to add, remove, search, and manage elements.

The reference book introduces collections such as\:

- `ArrayList`
- `Hashtable`
- Generic collections such as `List<T>`, `Queue<T>`, `Stack<T>`, and `Dictionary<TKey, TValue>`

### 2\. ArrayList

**Definition\:** `ArrayList` is a collection that can store elements of different data types and can dynamically increase or decrease its size.

Unlike an ordinary array, you do not need to specify its size in advance.

**Example\:**

```csharp
using System;
using System.Collections;

class Program
{
    static void Main()
    {
        ArrayList numbers = new ArrayList();

        numbers.Add(10);
        numbers.Add(20);
        numbers.Add(30);
        numbers.Add(40);

        Console.WriteLine("Elements:");

        foreach (var number in numbers)
        {
            Console.WriteLine(number);
        }

        numbers.Remove(20);

        Console.WriteLine("After removing 20:");

        foreach (var number in numbers)
        {
            Console.WriteLine(number);
        }

        Console.WriteLine("Count: " + numbers.Count);
    }
}
```

Output\:

```text
Elements:
10
20
30
40
After removing 20:
10
30
40
Count: 3
```

**Important ArrayList methods and properties\:**

| Method/property | Purpose |
|--------|--------|
| `Add()` | Adds an element |
| `Remove()` | Removes a specified element |
| `RemoveAt()` | Removes an element by index |
| `Insert()` | Inserts an element at an index |
| `Clear()` | Removes all elements |
| `Contains()` | Checks whether an element exists |
| `Count` | Returns the number of elements |
| `Sort()` | Sorts the elements |

**Disadvantage\:** An `ArrayList` can store different data types. This flexibility can cause type-related errors when retrieving elements, and value types may require boxing and unboxing.

### 3\. Hashtable

**Definition\:** A `Hashtable` stores data as key-value pairs. Each value is associated with a unique key.

Think of a student record\:

| Key | Value |
|--------|--------|
| Name | Ram |
| Age | 22 |
| Address | Kathmandu |

You use the key to retrieve the corresponding value.

**Example\:**

```csharp
using System;
using System.Collections;

class Program
{
    static void Main()
    {
        Hashtable student = new Hashtable();

        student.Add("Name", "Ram");
        student.Add("Age", 22);
        student.Add("Address", "Kathmandu");

        Console.WriteLine(student["Name"]);
        Console.WriteLine(student["Age"]);
        Console.WriteLine(student["Address"]);
    }
}
```

Output\:

```text
Ram
22
Kathmandu
```

You can also iterate through the keys and values\:

```csharp
foreach (DictionaryEntry item in student)
{
    Console.WriteLine(item.Key + " : " + item.Value);
}
```

**Important methods\:**

| Method/property | Purpose |
|--------|--------|
| `Add(key, value)` | Adds a key-value pair |
| `Remove(key)` | Removes an item using its key |
| `ContainsKey(key)` | Checks whether a key exists |
| `ContainsValue(value)` | Checks whether a value exists |
| `Clear()` | Removes all items |
| `Count` | Returns the number of items |

A key must be unique. Adding a duplicate key using `Add()` causes an exception.

### 4\. Generic Collections

The reference book next introduces **Generics**\.

**Definition\:** Generics allow classes, methods, interfaces, and other types to work with different data types while maintaining type safety.

For example, instead of using an `ArrayList` that accepts different types, we can use `List<int>` to store only integers.

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        List<int> numbers = new List<int>();

        numbers.Add(10);
        numbers.Add(20);
        numbers.Add(30);

        foreach (int number in numbers)
        {
            Console.WriteLine(number);
        }
    }
}
```

Output\:

```text
10
20
30
```

If you try to add a string to `List<int>`, the compiler reports a type error.

**Common generic collections from the book\:**

| Collection | Purpose |
|--------|--------|
| `List<T>` | Stores elements in a dynamically sized list |
| `Stack<T>` | Last In, First Out (LIFO) |
| `Queue<T>` | First In, First Out (FIFO) |
| `LinkedList<T>` | Stores elements as linked nodes |
| `Dictionary<TKey, TValue>` | Stores key-value pairs |
| `SortedList<TKey, TValue>` | Stores key-value pairs sorted by key |

`T` represents a type parameter. For example, `List<int>` means a list of integers, while `List<string>` means a list of strings.

### 5\. ArrayList vs List

## Response:
11/28/2026, 6:14:26 PM · gpt-6

> **Inspecting Source Files and Contact Sheets**
>
>
> ****
>
> 
>
> **Inspected source files, contact sheets, and indexer lesson pages**
>
> 
>
> Worked for 34s

Before moving to File Handling, there is one topic from the reference book that we skipped: **Indexers**\. Let's cover it first, then continue with File I/O.

## 1\. Indexers in C\#

Reference book: Unit 1, printed pages 62-64

**Definition\:** An indexer is a special property in C\# that allows an object to be accessed like an array using an index (`[]`\).

Normally, we access an object's properties by name\:

```csharp
student.Name
```

With an indexer, we can access an object's data using an index\:

```csharp
team[0]
team[1]
```

### Syntax

```csharp
public returnType this[parameterType index]
{
    get
    {
        // Return a value
    }
    set
    {
        // Assign a value
    }
}
```

- `this` identifies the current object.
- `get` returns the value at the specified index.
- `set` assigns a value at the specified index.
- `value` is the value being assigned.

### Complete example

This follows the same idea as the reference book's `IndexerClass` example.

```csharp
using System;

class Team
{
    private string[] names = new string[5];

    public string this[int index]
    {
        get
        {
            return names[index];
        }
        set
        {
            names[index] = value;
        }
    }
}

class Program
{
    static void Main()
    {
        Team team = new Team();

        team[0] = "Ram";
        team[1] = "Sita";
        team[2] = "Hari";
        team[3] = "Gita";
        team[4] = "John";

        for (int i = 0; i < 5; i++)
        {
            Console.WriteLine(team[i]);
        }
    }
}
```

Output\:

```text
Ram
Sita
Hari
Gita
John
```

**How does it work?**

When we write\:

```csharp
team[0] = "Ram";
```

C\# calls the indexer's `set` accessor and stores `"Ram"` at index 0.

When we write\:

```csharp
Console.WriteLine(team[0]);
```

C\# calls the `get` accessor and returns the stored value.

### Important characteristics of indexers

1. Indexers are defined using the `this` keyword.
2. They use `get` and `set` accessors.
3. They allow objects to be accessed using `[]`\.
4. They can be overloaded.
5. They are instance members and cannot be declared `static`\.
6. They must have at least one parameter.
7. Unlike ordinary properties, indexers are identified by their signatures.

### Indexer vs Property

| Indexer | Property |
|--------|--------|
| Accessed using `[]` | Accessed using a name |
| Uses `this` keyword | Uses a property name |
| Can accept parameters | Ordinary properties do not accept parameters |
| Used to access indexed data | Used to access an object's value |

**Likely exam question\:** Define an indexer. Explain its syntax and implementation with a suitable C\# program.

---

## 2\. C\# File Handling and I/O

Reference book: Unit 1, printed pages 70-75

### What is File Handling?

File handling means creating, reading, writing, updating, and deleting files using a programming language.

For example, imagine a student management application. You might want to save student names in a file so that the data remains available after the application closes.

C\# provides file-handling classes mainly through the `System.IO` namespace.

```csharp
using System.IO;
```

### Important classes in System.IO

| Class | Purpose |
|--------|--------|
| `File` | Creates, copies, deletes and reads files |
| `FileInfo` | Provides instance-based file operations and information |
| `Directory` | Creates, deletes and manages directories |
| `DirectoryInfo` | Provides instance-based directory operations |
| `FileStream` | Reads and writes file data as bytes |
| `StreamReader` | Reads text from a file |
| `StreamWriter` | Writes text to a file |
| `BinaryReader` | Reads binary data |
| `BinaryWriter` | Writes binary data |
| `MemoryStream` | Works with data stored in memory |

### 3\. Writing to a file using StreamWriter

**StreamWriter** is used to write text into a file.

Example\:

```csharp
using System;
using System.IO;

class Program
{
    static void Main()
    {
        using (StreamWriter writer =
               new StreamWriter("students.txt"))
        {
            writer.WriteLine("Ram");
            writer.WriteLine("Sita");
            writer.WriteLine("Hari");
        }

        Console.WriteLine("File written successfully.");
    }
}
```

Output\:

```text
File written successfully.
```

This creates `students.txt` in the application's working directory.

Its content will be\:

```text
Ram
Sita
Hari
```

`using` ensures that the writer is disposed of and the file is closed, even if an exception occurs.

### 4\. Reading a file using StreamReader

**StreamReader** is used to read text from a file.

```csharp
using System;
using System.IO;

class Program
{
    static void Main()
    {
        using (StreamReader reader =
               new StreamReader("students.txt"))
        {
            string? line;

            while ((line = reader.ReadLine()) != null)
            {
                Console.WriteLine(line);
            }
        }
    }
}
```

Output\:

```text
Ram
Sita
Hari
```

Important methods\:

| Method | Purpose |
|--------|--------|
| `Read()` | Reads a single character |
| `ReadLine()` | Reads one line |
| `ReadToEnd()` | Reads the remaining content |
| `Close()` | Closes the reader |
| `Dispose()` | Releases resources |

### 5\. FileStream

**FileStream** is used to read and write data in a file as a sequence of bytes.

It is useful when working with binary data, such as images, audio, and documents.

Example\:

```csharp
using System;
using System.IO;
using System.Text;

class Program
{
    static void Main()
    {
        string message = "Hello C# File Handling!";

        byte[] data = Encoding.UTF8.GetBytes(message);

        using (FileStream file =
               new FileStream(
                   "message.txt",
                   FileMode.Create,
                   FileAccess.Write))
        {
            file.Write(data, 0, data.Length);
        }

        Console.WriteLine("Data written successfully.");
    }
}
```

Important `FileMode` values\:

| FileMode | Meaning |
|--------|--------|
| `Create` | Creates a new file or overwrites an existing one |
| `CreateNew` | Creates a new file; fails if it already exists |
| `Open` | Opens an existing file |
| `OpenOrCreate` | Opens a file or creates it if missing |
| `Append` | Opens a file and writes at the end |
| `Truncate` | Opens an existing file and removes its contents |

### 6\. File class

The `File` class provides convenient static methods for file operations.

```csharp
using System;
using System.IO;

class Program
{
    static void Main()
    {
        File.WriteAllText("info.txt", "Learning ASP.NET Core");

        string content = File.ReadAllText("info.txt");

        Console.WriteLine(content);

        Console.WriteLine(File.Exists("info.txt"));

        File.AppendAllText("info.txt", "\nLearning C#");

        File.Delete("info.txt");
    }
}
```

Important methods\:

- `File.Create()`
- `File.Copy()`
- `File.Delete()`
- `File.Exists()`
- `File.ReadAllText()`
- `File.WriteAllText()`
- `File.AppendAllText()`

### 7\. Directory class

The `Directory` class provides methods to manage folders.

```csharp
using System;
using System.IO;

class Program
{
    static void Main()
    {
        Directory.CreateDirectory("MyFolder");

        Console.WriteLine(
            Directory.Exists("MyFolder"));

        Directory.Delete("MyFolder");

        Console.WriteLine("Directory deleted.");
    }
}
```

Important methods\:

| Method | Purpose |
|--------|--------|
| `CreateDirectory()` | Creates a directory |
| `Delete()` | Deletes a directory |
| `Exists()` | Checks whether a directory exists |
| `GetFiles()` | Returns files in a directory |
| `GetDirectories()` | Returns subdirectories |
| `GetCurrentDirectory()` | Gets the current working directory |

### 8\. FileStream vs StreamReader vs StreamWriter

| Class | Main purpose | Data |
|--------|--------|--------|
| FileStream | Reads and writes raw file data | Bytes |
| StreamReader | Reads text | Characters |
| StreamWriter | Writes text | Characters |

**Exam tip\:** Remember this distinction. It is a common conceptual question.

---

## Practical exercise

Create a console application and run\:

```bash
dotnet new console -n FileHandlingDemo
cd FileHandlingDemo
```

Replace the code in `Program.cs` with this\:

```csharp
using System;
using System.IO;

class Program
{
    static void Main()
    {
        string path = "student.txt";

        // Write data
        using (StreamWriter writer = new StreamWriter(path))
        {
            writer.WriteLine("Name: Ram");
            writer.WriteLine("Course: BSc CSIT");
            writer.WriteLine("Semester: 6");
        }

        // Read data
        Console.WriteLine("Student Information:");

        using (StreamReader reader = new StreamReader(path))
        {
            Console.WriteLine(reader.ReadToEnd());
        }
    }
}
```

Run\:

```bash
dotnet run
```

This small program combines file writing and reading.

## Exam-focused questions

1. What is file handling? Explain the `System.IO` namespace.
2. Explain `FileStream`, `StreamReader`, and `StreamWriter`\.
3. Differentiate between `File` and `FileInfo`\.
4. Explain different file modes in C\#.
5. Write a C\# program to write and read data from a text file.
6. Explain the purpose of the `Directory` class.

---

**Next topic in Unit 1: LINQ (Language Integrated Query)** - one of the most important topics for working with collections and retrieving data in C\#.

## Response:
11/28/2026, 6:25:17 PM · gpt-6

> **Inspecting PDF and Page Files**
>
>
> ****
>
> 
>
> **Inspected and analyzed high-resolution PDF pages 79–101**
>
> 
>
> Worked for 1m 6s

## Unit 1 - LINQ (Language Integrated Query)

Reference book: Unit 1, printed pages 76-82

### 1\. What is LINQ?

**LINQ stands for Language Integrated Query.**

LINQ is a feature of C\# that allows us to query data from different data sources using a common syntax.

In simple words, LINQ helps us **search, filter, sort, group, and select data** without writing lengthy loops.

For example, suppose we have student marks\:

```csharp
int[] marks = { 97, 92, 81, 60 };
```

We want to find marks greater than 80.

Without LINQ, we might write\:

```csharp
foreach (int mark in marks)
{
    if (mark > 80)
    {
        Console.WriteLine(mark);
    }
}
```

Using LINQ\:

```csharp
var result = from mark in marks
             where mark > 80
             select mark;

foreach (int mark in result)
{
    Console.WriteLine(mark);
}
```

Output\:

```text
97
92
81
```

Notice how LINQ makes the query shorter and easier to understand.

### 2\. Why do we use LINQ?

According to the reference book, LINQ was introduced to make querying data easier and more readable.

Its main advantages include\:

1. **Less code\:** Performs filtering and selection with fewer statements.
2. **Readability\:** Queries are easier to understand.
3. **Type checking\:** Supports compile-time type checking.
4. **Multiple data sources\:** Can work with objects, collections, databases and XML.
5. **Consistency\:** Uses a common query approach for different data sources.
6. **Integration with C\#\:** Supports features such as lambda expressions, extension methods and anonymous types.

### 3\. Architecture of LINQ

The reference book describes LINQ as a three-layer architecture\:

**Top layer: LINQ Query Expression**

C\# and other .NET languages

**Middle layer: LINQ Providers**

LINQ to Objects, LINQ to SQL, LINQ to XML, LINQ to Entities

**Bottom layer: Data Sources**

Objects, collections, relational databases and XML

Explanation\:

- Top layer: Where developers write LINQ queries.
- Middle layer: Provides the technology to execute queries against different data sources.
- Bottom layer: Contains the actual data.

The textbook identifies these important LINQ technologies\:

| Technology | Purpose |
|--------|--------|
| LINQ to Objects | Queries in-memory collections |
| LINQ to SQL | Queries SQL Server databases |
| LINQ to XML | Queries and works with XML |
| LINQ to Entities | Queries entity-based data sources |

*Modern .NET note\:* LINQ to SQL and LINQ to Entities are different technologies. Today, Entity Framework Core is commonly used for database queries in ASP.NET Core.

### 4\. Three parts of a LINQ query operation

This is an important point from your reference book.

Every LINQ query operation consists of three actions\:

1. Obtain the data source.
2. Create the query.
3. Execute the query.

Let's understand each step.

**Step 1 - Obtain the data source**

```csharp
int[] scores = { 97, 92, 81, 60 };
```

**Step 2 - Create the query**

```csharp
var scoreQuery = from score in scores
                 where score > 80
                 select score;
```

**Step 3 - Execute the query**

```csharp
foreach (int score in scoreQuery)
{
    Console.WriteLine(score);
}
```

Output\:

```text
97
92
81
```

Important: In this example, the query is executed when the `foreach` iterates over it. This is called *deferred execution*\.

### 5\. LINQ Query Syntax

The reference book demonstrates the following basic query structure\:

```csharp
var result = from item in collection
             where condition
             select item;
```

Understand the keywords\:

| Keyword | Purpose |
|--------|--------|
| `from` | Specifies the data source and range variable |
| `in` | Identifies the collection |
| `where` | Filters data based on a condition |
| `select` | Specifies what data to return |
| `orderby` | Sorts the results |
| `group` | Groups data |

Example - Find tutorial names from a list\:

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

class Program
{
    static void Main()
    {
        List<string> courses = new List<string>
        {
            "C# Tutorials",
            "VB.NET Tutorials",
            "C++",
            "MVC Tutorials",
            "Java"
        };

        var result = from course in courses
                     where course.Contains("Tutorials")
                     select course;

        foreach (string course in result)
        {
            Console.WriteLine(course);
        }
    }
}
```

Output\:

```text
C# Tutorials
VB.NET Tutorials
MVC Tutorials
```

### 6\. LINQ with Objects - Student Example

This is especially useful for understanding how LINQ works with a collection of objects.

Suppose we have five students and want to find students whose age is greater than 12 and less than 20.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

class Student
{
    public int StudentID { get; set; }
    public string StudentName { get; set; } = "";
    public int Age { get; set; }
}

class Program
{
    static void Main()
    {
        List<Student> students = new List<Student>
        {
            new Student { StudentID = 1, StudentName = "John", Age = 13 },
            new Student { StudentID = 2, StudentName = "Moin", Age = 21 },
            new Student { StudentID = 3, StudentName = "Bill", Age = 18 },
            new Student { StudentID = 4, StudentName = "Ram", Age = 20 },
            new Student { StudentID = 5, StudentName = "Ron", Age = 15 }
        };

        var result = from s in students
                     where s.Age > 12 && s.Age < 20
                     select s;

        foreach (Student s in result)
        {
            Console.WriteLine(s.StudentName);
        }
    }
}
```

Output\:

```text
John
Bill
Ron
```

This example is important because it shows that LINQ can query not only simple integers and strings, but also collections of custom objects.

### 7\. LINQ to XML

Your reference book also introduces **LINQ to XML**, which allows developers to query, create, modify, and work with XML documents using LINQ.

**What is XML?**

XML stands for Extensible Markup Language. It stores data using tags.

Example\:

```xml
<Departments>
    <Department>Account</Department>
    <Department>Sales</Department>
    <Department>Marketing</Department>
</Departments>
```

C\# provides classes in the `System.Xml.Linq` namespace to work with XML.

Important classes mentioned in the book include\:

- `XAttribute`
- `XCData`
- `XComment`
- `XContainer`
- `XDeclaration`
- `XDocument`
- `XElement`
- `XName`
- `XNamespace`
- `XNode`
- `XObject`
- `XText`

**Example: Read XML using LINQ**

```csharp
using System;
using System.Linq;
using System.Xml.Linq;

class Program
{
    static void Main()
    {
        string myXML = @"
        <Departments>
            <Department>Account</Department>
            <Department>Sales</Department>
            <Department>Pre-Sales</Department>
            <Department>Marketing</Department>
        </Departments>";

        XDocument xdoc = XDocument.Parse(myXML);

        var result = xdoc
            .Element("Departments")!
            .Descendants();

        foreach (XElement item in result)
        {
            Console.WriteLine("Department Name: " + item.Value);
        }
    }
}
```

Output\:

```text
Department Name: Account
Department Name: Sales
Department Name: Pre-Sales
Department Name: Marketing
```

Explanation\:

- `XDocument.Parse()` loads XML from a string.
- `Element()` selects an XML element.
- `Descendants()` gets the descendant elements.
- `Value` retrieves the text inside an element.

### 8\. Lambda Expressions

Reference book: printed pages 82-83

**Definition\:** A lambda expression is a concise way of writing an anonymous function (a function without a declared name).

Lambda expressions use the `=>` operator, called the lambda operator.

**Syntax\:**

```csharp
(input parameters) => expression
```

For example\:

```csharp
y => y * y
```

This means: take a value `y` and return its square.

**Complete example from the same concept in your book\:**

```csharp
using System;

delegate int Calculate(int i);

class Program
{
    static void Main()
    {
        Calculate myDelegate = y => y * y;

        int result = myDelegate(5);

        Console.WriteLine(result);
    }
}
```

Output\:

```text
25
```

Explanation\:

1. `Calculate` defines a delegate that accepts an integer and returns an integer.
2. `y => y * y` is the lambda expression.
3. `myDelegate(5)` passes 5 to the lambda.
4. The result is $5 \times 5 = 25$\.

**Types of lambda expressions**

*Expression lambda\:* Contains a single expression.

```csharp
x => x * x
```

*Statement lambda\:* Contains a block of statements.

```csharp
x =>
{
    int result = x * x;
    return result;
}
```

**Async lambda\:** The book also introduces asynchronous lambdas using the `async` keyword.

```csharp
Func<Task<string>> getWordAsync =
    async () => "Hello";
```

This is an asynchronous lambda returning a `Task<string>`\.

### 9\. Lambda expressions with LINQ

Lambda expressions can be used with standard LINQ query operators.

For example, find odd numbers and calculate their average\:

```csharp
using System;
using System.Linq;

class Program
{
    static void Main()
    {
        int[] numbers = { 1, 1, 2, 3, 5, 8, 13, 21, 34 };

        double average = numbers
            .Where(num => num % 2 == 1)
            .Average();

        Console.WriteLine(average);
    }
}
```

Output\:

```text
9
```

Explanation\:

- `Where()` filters the odd numbers.
- `num => num % 2 == 1` checks whether a number is odd.
- `Average()` calculates the average of the filtered numbers.

**LINQ Query Syntax vs Method Syntax**

| Query syntax | Method syntax |
|--------|--------|
| Uses `from`, `where`, `select` | Uses methods such as `Where()` and `Select()` |
| Similar to SQL | Uses method calls and lambda expressions |
| Declarative style | Method-based style |

Both approaches can perform LINQ queries.

---

## Unit 1 - LINQ revision

| Topic | What to remember |
|--------|--------|
| LINQ | Language Integrated Query |
| LINQ architecture | Query expression, provider and data source |
| Three query steps | Obtain source, create query, execute query |
| `from` | Selects data source |
| `where` | Filters records |
| `select` | Selects returned data |
| LINQ to Objects | Queries collections |
| LINQ to XML | Queries XML documents |
| Lambda | Anonymous function using `=>` |
| `Where()` | Filters elements |
| `Average()` | Calculates average |

**Likely examination questions**

1. Define LINQ and explain its architecture.
2. Explain the three parts of a LINQ query operation.
3. Explain LINQ to Objects with an example.
4. What is LINQ to XML? Explain with a C\# program.
5. Define lambda expressions and explain their syntax.
6. Explain the use of lambda expressions with standard query operators.

---

## What's next?

The next section of your reference book is **Attributes: Attribute Classes, Named and Positional Attribute Parameters, Attribute Targets, and Predefined Attributes**\.

After that, we'll finish the remaining Unit 1 material and move to Unit 2 - Introduction to ASP.NET.

## Response:
11/28/2026, 8:04:32 PM · gpt-6

> **Inspecting Scanned Pages 94–101**
>
>
> ****
>
> 
>
> **Inspected scanned pages 94–101**
>
> 
>
> **Located conversation attachments and materialized raw file for analysis**
>
> 
>
> **Inspecting Unit 1 Pages 94–101**
>
>
> **Inspected Unit 1 pages and analyzed rendered page images**
>
> 
>
> Worked for 3m

## Unit 1 - Attributes in C\#

Reference book: Unit 1, printed pages 83-89

### 1\. What is an Attribute?

**Definition\:** An attribute is a declarative tag used to provide additional information (metadata) about program elements such as classes, methods, properties, structures and assemblies.

In simple words, an attribute adds information about your code that tools, the compiler or the runtime can use.

Attributes are written inside square brackets `[]` immediately before the element to which they apply.

**Example\:**

```csharp
[Obsolete("Use NewMethod instead")]
static void OldMethod()
{
    Console.WriteLine("Old method");
}
```

Here, `[Obsolete]` marks the method as outdated and tells developers to use another method.

### 2\. Attribute syntax

The reference book gives this general syntax\:

```csharp
[AttributeName(positional_parameters, named_parameter = value)]
programElement
```

There are two kinds of parameters\:

- **Positional parameters\:** Essential information passed in a particular order to the attribute constructor.
- **Named parameters\:** Optional information specified by name.

Example\:

```csharp
[Obsolete("Use NewMethod instead", true)]
static void OldMethod()
{
}
```

Here\:

- `"Use NewMethod instead"` is the positional message.
- `true` is the positional error setting.
- When `true` is used, calling the obsolete method produces a compiler error rather than just a warning.

### 3\. Predefined Attributes

Your textbook describes three predefined attributes\:

1. `AttributeUsage`
2. `Conditional`
3. `Obsolete`

#### A. AttributeUsage

**Definition\:** `AttributeUsage` specifies which program elements a custom attribute can be applied to.

For example, an attribute might be allowed on classes, methods, fields or properties.

Example\:

```csharp
using System;

[AttributeUsage(
    AttributeTargets.Class |
    AttributeTargets.Method,
    AllowMultiple = true,
    Inherited = false)]
public class MyAttribute : Attribute
{
}
```

Explanation\:

- `AttributeTargets.Class`\: Can be applied to classes.
- `AttributeTargets.Method`\: Can be applied to methods.
- `AllowMultiple = true`\: Allows multiple instances on the same target.
- `Inherited = false`\: Derived classes do not inherit the attribute.

Important `AttributeTargets` values include\:

| Target | Applies to |
|--------|--------|
| `Class` | Classes |
| `Method` | Methods |
| `Constructor` | Constructors |
| `Property` | Properties |
| `Field` | Fields |
| `Assembly` | Assemblies |
| `Struct` | Structures |
| `Interface` | Interfaces |
| `All` | All supported targets |

#### B. Conditional

**Definition\:** The `Conditional` attribute marks a method whose calls are included in the compiled program only when a specified compilation symbol is defined.

Example based on the book\:

```csharp
#define DEBUG

using System;
using System.Diagnostics;

class MyClass
{
    [Conditional("DEBUG")]
    public static void Message(string msg)
    {
        Console.WriteLine(msg);
    }
}

class Program
{
    static void Main()
    {
        MyClass.Message("Hello from DEBUG");
    }
}
```

Output when `DEBUG` is defined\:

```text
Hello from DEBUG
```

If the `DEBUG` symbol is not defined, calls to this conditional method are omitted by the compiler.

**Remember\:** `Conditional` affects whether calls to a method are compiled; it does not simply hide the method's definition.

#### C. Obsolete

**Definition\:** The `Obsolete` attribute marks a program element that should no longer be used. It informs developers that an alternative should be used.

Syntax\:

```csharp
[Obsolete("message", isError)]
```

Example\:

```csharp
using System;

class MyClass
{
    [Obsolete("Use NewMethod instead", true)]
    public static void OldMethod()
    {
        Console.WriteLine("Old method");
    }

    public static void NewMethod()
    {
        Console.WriteLine("New method");
    }
}

class Program
{
    static void Main()
    {
        MyClass.NewMethod();

        // MyClass.OldMethod(); // Compiler error
    }
}
```

If the second parameter is `false` or omitted, using the obsolete method normally produces a compiler warning. If it is `true`, it produces a compiler error.

### 4\. Creating Custom Attributes

C\# allows developers to create their own attributes to store additional information about program elements.

The reference book explains four steps\:

1. Declare a custom attribute.
2. Construct the custom attribute.
3. Apply the custom attribute to a target program element.
4. Access attributes through Reflection.

**Step 1 - Declare a custom attribute**

A custom attribute class must inherit from `System.Attribute`\.

```csharp
using System;

public class BugInfoAttribute : Attribute
{
}
```

**Step 2 - Construct the custom attribute**

Let's create an attribute that stores a bug number and developer name.

```csharp
using System;

[AttributeUsage(AttributeTargets.Class)]
public class BugInfoAttribute : Attribute
{
    public int BugNumber { get; }
    public string Developer { get; }
    public string Message { get; set; }

    public BugInfoAttribute(int bugNumber, string developer)
    {
        BugNumber = bugNumber;
        Developer = developer;
        Message = "";
    }
}
```

Here\:

- `BugNumber` and `Developer` are supplied through the constructor.
- `Message` is an optional named property.

**Step 3 - Apply the custom attribute**

```csharp
[BugInfo(101, "Ram", Message = "Fixed calculation error")]
class Calculator
{
}
```

Notice that we can write `[BugInfo]` instead of `[BugInfoAttribute]`\. C\# allows the `Attribute` suffix to be omitted when applying attributes.

**Step 4 - Access the attribute through Reflection**

Reflection allows a program to inspect information about types and their members at runtime.

```csharp
using System;
using System.Reflection;

class Program
{
    static void Main()
    {
        Type type = typeof(Calculator);

        var attribute = type.GetCustomAttribute<BugInfoAttribute>();

        if (attribute != null)
        {
            Console.WriteLine(attribute.BugNumber);
            Console.WriteLine(attribute.Developer);
            Console.WriteLine(attribute.Message);
        }
    }
}
```

Output\:

```text
101
Ram
Fixed calculation error
```

This completes the basic custom-attribute process from the reference book.

### 5\. Attribute targets and multiple attributes

An attribute target identifies the program element to which an attribute applies.

For example\:

```csharp
[Obsolete("Use another class")]
public class OldCalculator
{
}
```

You can also apply multiple attributes to the same element\:

```csharp
[Attribute1]
[Attribute2]
public class MyClass
{
}
```

Or\:

```csharp
[Attribute1, Attribute2]
public class MyClass
{
}
```

This is possible when the attributes allow the specified target and usage.

---

## Unit 1 - Asynchronous Programming using async and await

Reference book: Unit 1, printed pages 89-90

This is particularly important because asynchronous programming appears in your past examination questions.

### 1\. What is asynchronous programming?

**Definition\:** Asynchronous programming is a programming approach that allows an application to continue performing other work while waiting for a time-consuming operation to complete.

Imagine a web application downloading a file.

- In synchronous programming, the application waits for the download operation to finish before continuing.
- In asynchronous programming, the application can continue doing other work while the download is in progress.

Examples of time-consuming operations\:

- Reading and writing files.
- Downloading data from the internet.
- Database operations.
- Calling web APIs.

### 2\. Synchronous vs Asynchronous

| Synchronous | Asynchronous |
|--------|--------|
| Executes an operation and waits for it to finish | Can suspend while waiting for an operation |
| May block the current thread | Usually avoids blocking the current thread during I/O waits |
| Can make applications less responsive | Helps applications remain responsive |
| Simpler for basic operations | Useful for long-running I/O operations |

### 3\. async and await keywords

C\# provides two important keywords\:

**`async`**

- Marks a method or lambda expression as asynchronous.
- Allows the use of `await` inside the method.
- Commonly used with `Task` and `Task<T>` return types.

**`await`**

- Waits asynchronously for a task to complete.
- Suspends the execution of the async method until the task completes.
- Allows the calling thread to perform other work.

### 4\. Basic example

```csharp
using System;
using System.Threading.Tasks;

class Program
{
    static async Task Main()
    {
        Console.WriteLine("Program started");

        await Task.Delay(3000);

        Console.WriteLine("Operation completed");
    }
}
```

Output\:

```text
Program started
Operation completed
```

The program waits approximately three seconds before displaying the second message.

`Task.Delay(3000)` represents an asynchronous delay. It does not block the current thread for those three seconds.

### 5\. Practical example - Asynchronous file reading

This is especially relevant to your examination because it combines file handling with asynchronous programming.

```csharp
using System;
using System.IO;
using System.Threading.Tasks;

class Program
{
    static async Task Main()
    {
        string content = await File.ReadAllTextAsync("student.txt");

        Console.WriteLine(content);
    }
}
```

Explanation\:

1. `File.ReadAllTextAsync()` starts an asynchronous file-reading operation.
2. `await` waits for the operation without blocking the current thread.
3. Once reading finishes, the content is returned.
4. `Console.WriteLine()` displays the file content.

### 6\. Important return types

| Return type | Meaning |
|--------|--------|
| `Task` | Asynchronous operation without a returned result |
| `Task<T>` | Asynchronous operation that returns a value of type `T` |
| `void` | Generally reserved for event handlers in asynchronous methods |

Example\:

```csharp
static async Task<string> GetMessageAsync()
{
    await Task.Delay(1000);

    return "Hello from async method";
}
```

Calling it\:

```csharp
string message = await GetMessageAsync();
Console.WriteLine(message);
```

Output\:

```text
Hello from async method
```

### 7\. The textbook's older HTTP example

Your reference book demonstrates asynchronous HTTP requests using `HttpWebRequest` and `GetResponseAsync()`\.

The old idea is\:

```csharp
var req = HttpWebRequest.Create(requestedUri);
var response = await req.GetResponseAsync();
```

The important concept is that `await` allows the program to wait for the HTTP response asynchronously.

**Modern .NET equivalent\:** `HttpClient` is preferred for new applications.

```csharp
using System;
using System.Net.Http;
using System.Threading.Tasks;

class Program
{
    static async Task Main()
    {
        using HttpClient client = new HttpClient();

        string response = await client.GetStringAsync(
            "https://example.com");

        Console.WriteLine(response);
    }
}
```

This sends an HTTP request and asynchronously retrieves the response content.

---

## Unit 1 - Final revision

(Unit 1 completed)

We have now covered the main topics from your Unit 1 reference book\:

| No. | Topic | Status |
|--------|--------|--------|
| 1 | Introduction to .NET Framework and architecture | Covered |
| 2 | C\# program structure and features | Covered |
| 3 | Control statements and loops | Covered |
| 4 | Access modifiers and methods | Covered |
| 5 | Method overloading, arrays and strings | Covered |
| 6 | Classes, objects, constructors and OOP | Covered |
| 7 | Inheritance, abstract classes and interfaces | Covered |
| 8 | Polymorphism and exception handling | Covered |
| 9 | Partial classes, delegates and events | Covered |
| 10 | Indexers and collections | Covered |
| 11 | File handling and I/O | Covered |
| 12 | LINQ and lambda expressions | Covered |
| 13 | Attributes and custom attributes | Covered |
| 14 | Asynchronous programming | Covered |

### Important Unit 1 examination questions

These are based on the reference book's discussion exercises and the topics we've covered\:

1. Explain the architecture of .NET Framework.
2. Differentiate between managed and unmanaged code.
3. Explain method overloading with a C\# program.
4. Explain inheritance and polymorphism.
5. Differentiate between abstract and sealed classes.
6. Explain interfaces with an example.
7. Define delegates and explain multicast delegates.
8. Explain exception handling with multiple catch blocks.
9. Write a program to read and write student information using files.
10. What is LINQ? Explain LINQ method syntax.
11. Define lambda expressions with an example.
12. Explain the purpose of `async` and `await`\.
13. What is a partial class? Explain with an example.
14. Explain custom attributes and their implementation.

**Next: Unit 2 - Introduction to ASP.NET.**

This is where we move from C\# language fundamentals into web development: ASP.NET, its architecture, web applications, server-side processing and the evolution toward ASP.NET Core.

## Response:
11/28/2026, 8:12:48 PM · gpt-6

> **Inspected Unit 2 source PDF pages**
>
> 
>
> **Inspecting Unit 2 Source Files**
>
>
> **Inspected and rendered Unit 2 source files and PDF pages**
>
> 
>
> Worked for 2m 12s

# Unit 2 - Introduction to ASP.NET

Now we move from C\# language fundamentals to web application development.

The reference book's Chapter 2 starts by explaining .NET, .NET Framework, ASP.NET, .NET Core, and then ASP.NET Web Forms and MVC. We'll follow that order, while distinguishing the older framework terminology in the book from the modern ASP.NET Core technology you'll use in practice.

## 1\. What is .NET?

According to the reference book, **\.NET is a software framework developed by Microsoft**\. It provides an environment for compiling and executing programs written in languages such as C\# and VB.NET.

In simple terms, .NET provides the tools, runtime, libraries, and environment needed to develop and run applications.

For example, you can use .NET to build\:

- Desktop applications
- Web applications
- Web APIs
- Mobile applications
- Cloud-based applications

### 2\. What is .NET Framework?

**\.NET Framework** is Microsoft's older development platform for building and running applications, particularly on Windows.

The book explains that it is used to develop\:

- Form-based applications
- Web-based applications
- Web services
- Desktop applications
- Server-based applications

It supports languages such as C\# and VB.NET.

An important point: .NET Framework is primarily Windows-based. It is different from modern cross-platform .NET.

## 3\. What is ASP.NET?

(Important definition)

**ASP.NET is a web application framework developed by Microsoft for building dynamic websites, web applications, and web services.**

The reference book describes ASP.NET as a web application framework and a subset of the .NET Framework. It was introduced as the successor to Classic ASP.

Let's understand the purpose.

Imagine you open a website and enter your username and password.

1. Your browser sends a request to the web server.
2. The server executes application code.
3. The application may communicate with a database.
4. The server generates a response.
5. Your browser displays the result.

ASP.NET provides the server-side framework and tools to build such applications.

Examples of ASP.NET applications\:

- Student management systems
- Online shopping websites
- Banking applications
- University portals
- Web APIs

### 4\. Difference between .NET and ASP.NET

This comparison is directly based on the table in your reference book.

| \.NET | ASP.NET |
|--------|--------|
| A software development platform/framework for building different types of applications | A web application framework within the .NET ecosystem |
| Supports desktop, web and server-side application development | Focuses on web applications |
| Used to build business applications | Used to build dynamic webpages and websites |
| Supports multiple .NET languages | Supports .NET-compliant languages for web development |

**Easy way to remember\:**

\.NET is the broader development platform. ASP.NET is the web development technology within that ecosystem.

## 5\. What is .NET Core?

The reference book describes .NET Core as a free, open-source, general-purpose development platform maintained by Microsoft. It runs on Windows, macOS and Linux.

It was designed to be\:

- Modular
- Lightweight
- Fast
- Cross-platform
- Open-source

This is especially relevant to your development environment because you use Arch Linux.

Unlike the old .NET Framework, .NET Core was designed to run on Linux and macOS as well as Windows.

### Why was .NET Core introduced?

The book explains some limitations of the older .NET Framework\:

1. It primarily ran on Windows.
2. It depended on Windows-specific APIs for many application types.
3. It was a machine-wide framework, meaning changes to the installed framework could affect applications depending on it.
4. Modern applications increasingly needed to run across different operating systems and devices.

Microsoft introduced .NET Core to provide a cross-platform, open-source platform that could be used across a wider range of application types.

### 6\. Characteristics of .NET Core

The reference book lists these characteristics\:

1. **Open-source framework\:** Source code is publicly available, and the project is maintained by Microsoft.
2. **Cross-platform\:** Runs on Windows, macOS and Linux.
3. **Consistent across architectures\:** Supports architectures such as x64, x86 and ARM.
4. **Wide range of applications\:** Supports web, desktop, cloud, IoT, machine learning, microservices and games.
5. **Supports multiple languages\:** Supports C\#, F\# and Visual Basic.
6. **Modular architecture\:** Uses NuGet packages so applications can include the libraries they need.
7. **CLI tools\:** Provides command-line tools for development and deployment.
8. **Flexible deployment\:** Applications can be deployed independently or using Docker containers.
9. **Compatibility\:** Supports interoperability with other .NET technologies through standard specifications.

### 7\. Components of .NET Core

Your textbook diagram identifies four main components\:

## \.NET Core components

**CLI Tools**

Command-line development and deployment tools

**Roslyn**

Compiler platform for C\# and Visual Basic

**CoreFX**

Set of framework libraries

**CoreCLR**

Runtime responsible for executing managed code, including JIT compilation and garbage collection

Let's understand them\:

- **CLI Tools\:** Allow developers to create, build, run and publish applications through the terminal.
- **Roslyn\:** The compiler platform used by C\# and Visual Basic.
- **CoreFX\:** The framework libraries providing common functionality.
- **CoreCLR\:** The runtime responsible for executing .NET applications.

For your Arch Linux setup, you have already used CLI commands such as\:

```bash
dotnet new console
dotnet build
dotnet run
```

Historical terminology note: The book uses .NET Core, CoreFX and CoreCLR because it was written around the .NET Core 3.x / .NET 5 transition. Modern .NET has evolved beyond those historical version labels.

### 8\. What is Mono?

**Definition\:** Mono is an open-source, cross-platform implementation of the .NET development platform.

The book explains that Mono was originally designed to provide a .NET Framework-compatible implementation on Linux. It later supported other operating systems, including Windows and macOS.

Important points from the reference\:

- Supports multiple operating systems.
- Is closely associated with C\# and .NET technologies.
- Can compile and execute C\# programs.
- Has been used in cross-platform development.
- Is associated with the Unity game engine.

**Simple example\:** Unity uses C\# for scripting game behavior. Historically, Mono has been one of the runtimes used to execute C\# scripts in Unity.

---

## 9\. ASP.NET Web Forms

(Older ASP.NET technology - understand for exams)

**Definition\:** ASP.NET Web Forms is a part of the ASP.NET web application framework used to develop web applications through server controls, events and code-behind files.

The reference book explains that Web Forms is one of the ASP.NET programming models available in Visual Studio.

### How Web Forms works

Imagine a webpage containing a button.

1. The user opens the webpage in a browser.
2. The browser sends a request to the server.
3. ASP.NET executes the Web Forms page and its server-side code.
4. Server controls generate HTML.
5. The server sends the generated HTML to the browser.
6. The browser displays the webpage.

The browser does not execute C\# server-side code. It receives the generated HTML, CSS and JavaScript.

### Main features of ASP.NET Web Forms

Your reference book lists the following features\:

**1\. Server Controls**

Server controls are objects placed on ASP.NET Web Forms pages. They execute on the server and generate HTML for the browser.

Examples include\:

- Button
- TextBox
- Label
- Calendar
- GridView

**2\. Master Pages**

Master Pages provide a consistent layout for multiple webpages.

For example, imagine a university website where every page has the same\:

- Header
- Navigation bar
- Footer
- Logo

Instead of writing the same layout repeatedly, a Master Page defines the common layout. Individual content pages provide their own content.

[![Introduction to MasterPage in ASP.NET](https://images.openai.com/static-rsc-4/hf26jI1qtdgziDETbJIi7JqzY0Zh4EGy-1t7ssI85o2HYA6Vn5uXloYg4ehHR0AZtxW9KF7Lts-2p0FUKyMAB8RbCj_U451PicGVs4PvfQY1qblNtDLrkahs5EIWLgYy9BJ4LiK_NEYLAWvKvraXxPv260q0dasQsMmQn9kknb9qvNBFS8gqWkk6GxPRkejq?purpose=fullsize)](https://www.thetechplatform.com/post/masterpage-in-asp-net)

**3\. Working with Data**

ASP.NET Web Forms provides data-bound controls to display and manage data.

For example\:

- Tables
- Text boxes
- Drop-down lists
- GridView

**4\. Membership**

ASP.NET Membership provides user account functionality such as\:

- Registration
- Login
- Password management
- Authorization

**5\. Client Script and Client Frameworks**

Client-side scripts enhance the user interface and can make asynchronous requests to the server.

**6\. Routing**

Routing maps incoming URLs to application resources or pages, even when the URL does not correspond to a physical file.

Example\:

```text
/student/profile
```

The application can map this URL to a particular page or handler.

**7\. State Management**

State management preserves information between requests.

For example, it can remember a user's selected items or login-related information.

**8\. Security**

The reference book discusses protection against threats such as\:

- Spoofing
- Tampering
- Repudiation
- Information disclosure
- Denial of service
- Elevation of privilege

These are commonly summarized as the STRIDE threat categories.

**9\. Performance**

ASP.NET Web Forms provides ways to improve page processing, data access, state management and application loading.

**10\. Internationalization**

Allows applications to display content according to users' language and regional preferences.

**11\. Debugging and Error Handling**

Provides facilities to diagnose errors and debug Web Forms applications.

**12\. Deployment and Hosting**

Applications can be deployed and hosted using technologies such as IIS and Azure.

## 10\. ASP.NET MVC

(Very important for exams)

**MVC stands for Model-View-Controller.**

According to the reference book, ASP.NET MVC is an open-source web development framework from Microsoft that uses the MVC architectural pattern to build web applications.

It provides an alternative to ASP.NET Web Forms.

The main purpose of MVC is to divide an application into three separate components.

### The three components of MVC

**Model**

Data and business logic

**View**

User interface

**Controller**

Handles requests

---

**1\. Model**

The Model represents the application's data and business logic.

For example, in a student management system, a Student model may contain\:

```csharp
public class Student
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public int Age { get; set; }
}
```

**2\. View**

The View represents the user interface. It displays data to users.

It commonly uses HTML, CSS and Razor syntax.

Example\:

```html
<h1>Welcome to Student Management</h1>
```

**3\. Controller**

The Controller handles incoming user requests, communicates with the Model when necessary, and selects the appropriate View or response.

Example\:

```csharp
public class HomeController : Controller
{
    public IActionResult Index()
    {
        return View();
    }
}
```

### How does MVC work?

Let's understand using a student website.

Suppose a user enters\:

```text
https://example.com/student
```

The request flow is\:

**1\. User / Browser**

Requests /student

**2\. Controller**

Receives and processes the request

**3\. Model**

Retrieves or processes student data

**4\. View**

Generates the HTML page

**5\. Browser**

Displays the response to the user

In simple steps\:

1. User enters a URL in the browser.
2. The request reaches the web application.
3. Routing identifies the appropriate controller and action.
4. The controller processes the request and may communicate with a model.
5. The controller returns a View or another response.
6. The browser receives the response.

**Important\:** The Model does not necessarily communicate with the database directly. It represents application data and business logic; data access is commonly handled through services or repositories.

### Advantages of MVC

1. **Separation of concerns\:** Separates data, user interface and request handling.
2. **Maintainability\:** Changes to one component are easier to manage.
3. **Testability\:** Controllers and business logic can be tested separately.
4. **Reusability\:** Models and other application components can be reused.
5. **Control over HTML\:** Developers have greater control over generated HTML.
6. **Parallel development\:** Different developers can work on different components.

### ASP.NET Web Forms vs ASP.NET MVC

| ASP.NET Web Forms | ASP.NET MVC |
|--------|--------|
| Uses Web Forms architecture | Uses Model-View-Controller architecture |
| Uses server controls | Uses Views, Models and Controllers |
| Uses event-driven programming | Uses request/action-based handling |
| Uses ViewState for certain state management | Does not use Web Forms ViewState |
| Supports code-behind files | Uses separate controller and view files |
| Less direct control over generated HTML | More direct control over HTML |

---

## 11\. Let's create your first ASP.NET Core MVC project

The reference book shows how to create an MVC project through Visual Studio. Since you use Arch Linux and VS Code, we'll use the equivalent modern .NET CLI approach.

First, check your SDK\:

```bash
dotnet --version
```

Create a project\:

```bash
dotnet new mvc -n StudentManagement
```

Enter the project\:

```bash
cd StudentManagement
```

Run it\:

```bash
dotnet run
```

The terminal will show a local address, usually similar to\:

```text
http://localhost:5000
```

Open the actual URL printed in your terminal in your browser.

[![Get started with ASP.NET Core MVC | Microsoft Learn](https://images.openai.com/static-rsc-4/S5CAeqEBMArrS2tBmmb8G8E67Ul-HBMySRoTw-cDYGMICW8X6G5kW4edZUBpoBm0wZNOp17HcD8OPPfIYpSK6S8PsLkLtww9qMYlfAl4g4qPY2fwg5N460CLM7lB0bO-M4qOSdjxjWAHlqnMqjINAg1dUUGh8F-qEhhdlV33Bco1Ds7yxE4kssza3yRqkUuf?purpose=fullsize)](https://learn.microsoft.com/th-th/aspnet/core/tutorials/first-mvc-app/start-mvc?tabs=visual-studio&view=aspnetcore-10.0)

[![Understanding ASP.NET Core Project Folder Structure | Pallikonda Naveen posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/bFXFh9zofAl9dCP85R0Qm_GxYOKSMqUVbV_0LN8LBRhyJGm16L7LJJAHuQ6-mmTAh2M8A97b15JvXJISlhUit2bK_n2WFE3x2yYxqPLeX-HE4fxWpXGmj1xys691ctvcpWX59r1Bak0V9g5fF_EFTB94yyv8_zEfk_3Oz9ylFZ2zH-6nDsOoxnrvKCGg_U1q?purpose=fullsize)](https://www.linkedin.com/posts/pallikonda-naveen19_understanding-aspnet-core-project-folder-activity-7355631734329131008-iwLh)

[![Asp.net core from empty to MVC – NightBaker](https://images.openai.com/static-rsc-4/ewXYQjm5iwD5-buYMSPWYSZsl9lxeTokZqGDVzNse5Mnu1RHDK_MUVVMFRNh9oLqmb2OtPtWw8hiuYX8AbMYyzIZL6BNCNOXaq6kSE2E7JxGGGt8LcrtEZXK_Cxkw3kROLWOA8K050NcKWNv14Q4MOe_3EFPtHcQ-91wQWrYqEEX8NvSHDQqtU-OmXFACvN9?purpose=fullsize)](https://nightbaker.github.io/asp.net/core/mvc/2019/09/20/asp-empty/)

[![Building ASP.NET Core MVC Application Using EF Core and ASP.NET Core 1.0](https://images.openai.com/static-rsc-4/g3kL2Wk_Yg34LsFXi88odi7pCUJaFGgBo_i-jRJr7w-CLa2KdqZjrQiV8-lM9lnJ9IJ-21mIFQCDRuWP8VkqhOUNbLLSIHW0PMlFMEtkRzg7PjLOsZdTbhHWOupaFQHzIkJCrs8oFif6ffc81YRTsYMyc4SR7bxDxkjubWE0r_qenJxp7IwB0hOYz-Bw9bAu?purpose=fullsize)](https://www.c-sharpcorner.com/article/building-asp-net-core-mvc-application-using-ef-core-and-asp-net-core-1-0/)

[![Getting Started With ASP.Net Core On Windows](https://images.openai.com/static-rsc-4/y2XGKzp3LY7V9B5paaUqm2Qqk48whOjIGYLHovLaRseMdD9zHGgEEBxl3ON9gn6PwzkRteet93y0PpY1Y5eP6zDXfw8MOAjvelMQwqqKjLjmKWMg1Ss1s-CsGUuwxHnR8GuQxLjrnPz_8TxcOLBW6TU7cadD1N3ECYrOVE954uARtq4WOQ0zB_Gixh4qbmQO?purpose=fullsize)](https://www.c-sharpcorner.com/article/understanding-the-asp-net-core-in-windows/)

### Understand the project structure

```text
StudentManagement/
│
├── Controllers/
│   └── HomeController.cs
│
├── Models/
│
├── Views/
│   ├── Home/
│   └── Shared/
│
├── wwwroot/
│   ├── css/
│   ├── js/
│   └── lib/
│
├── Program.cs
└── StudentManagement.csproj
```

| Folder/file | Purpose |
|--------|--------|
| Controllers | Contains controller classes |
| Models | Contains application data models |
| Views | Contains Razor views |
| wwwroot | Stores static files such as CSS, JavaScript and images |
| Program.cs | Configures and starts the application |
| `.csproj` | Contains project configuration and dependencies |

We will work with these files practically when we study the MVC application creation chapter in Unit 4.

---

## Unit 2 - Quick examination revision

**Important definitions to memorize\:**

- **\.NET\:** Microsoft's development platform for building and running applications.
- **ASP.NET\:** Microsoft's web application framework.
- **\.NET Core\:** The historical cross-platform, open-source implementation of .NET.
- **Mono\:** An open-source cross-platform .NET implementation.
- **ASP.NET Web Forms\:** An older ASP.NET model based on server controls and event-driven programming.
- **ASP.NET MVC\:** A web development framework based on Model, View and Controller.

**Likely exam questions\:**

1. Define ASP.NET. Explain its features.
2. Differentiate between .NET and ASP.NET.
3. What is .NET Core? Explain its characteristics.
4. Explain the components of .NET Core.
5. What is Mono?
6. Explain ASP.NET Web Forms and its features.
7. Define ASP.NET MVC and explain its architecture with a diagram.
8. Differentiate between ASP.NET Web Forms and ASP.NET MVC.

**Next lesson\:** We will continue Unit 2 with the remaining ASP.NET MVC material and the practical creation of an MVC application, following the reference book.

## Response:
11/28/2026, 8:19:09 PM · gpt-6

> **Inspecting PDF source file metadata**
>
>
> ****
>
> 
>
> **Inspected and analyzed PDF metadata, pages, and rendered images**
>
> 
>
> Worked for 5m 4s

# Unit 2 - Introduction to ASP.NET (continued)

We have reached the remaining part of Unit 2 in your reference book, covering **ASP.NET Web API, ASP.NET Core, creating an ASP.NET Core project, and the .NET CLI**\.

The book uses older technologies such as ASP.NET Web API 2 and .NET Core 3.1. I'll explain those concepts in the book's context, then show the equivalent approach using modern ASP.NET Core so you can practise on Arch Linux.

## 1\. ASP.NET Web API

### What is ASP.NET Web API?

ASP.NET Web API is a framework used to build HTTP-based services that can be accessed by different clients, such as\:

- Web browsers
- Mobile applications
- Desktop applications
- Other web applications

It is especially useful for creating RESTful services.

**Simple example\:** Imagine a student management system. A mobile app and a website both need to retrieve student information. Instead of building the same database logic twice, we create a Web API that provides student data to both applications.

**How a Web API works**

**Client application**

Browser, mobile app, desktop app

HTTP request / HTTP response

**ASP.NET Web API**

Processes requests and returns data

**Database**

Stores application data

For example, a client might send\:

```http
GET /api/students
```

The API might respond with JSON\:

```json
[
  {
    "id": 1,
    "name": "Ram",
    "age": 22
  },
  {
    "id": 2,
    "name": "Sita",
    "age": 21
  }
]
```

JSON is a common format for exchanging data between applications.

### Characteristics of ASP.NET Web API

According to the reference book\:

1. It is suitable for building RESTful services.
2. It is built on top of ASP.NET and supports the ASP.NET request/response pipeline.
3. It maps HTTP verbs to method names.
4. It supports different response formats, including JSON, XML and BSON.
5. It can be hosted in IIS, self-hosted, or hosted on another compatible web server.
6. It provides `HttpClient` for communicating with Web API servers.

**Important HTTP verbs\:**

| HTTP verb | Purpose | Example |
|--------|--------|--------|
| GET | Retrieve data | Get students |
| POST | Create data | Add a student |
| PUT | Update data | Update a student |
| DELETE | Delete data | Delete a student |

### Creating a Web API project

The book describes two approaches\:

1. Web API with MVC Project
2. Stand-alone Web API Project

**Web API with MVC Project\:** The book describes creating an ASP.NET MVC project and adding Web API functionality. It includes both MVC and API-related components.

**Stand-alone Web API Project\:** Creates an API project without the MVC user-interface components.

The book's Visual Studio instructions use the old ASP.NET Web Application template and NuGet packages. In modern ASP.NET Core, you can create a Web API directly using the CLI\:

```bash
dotnet new webapi -n StudentApi
cd StudentApi
dotnet run
```

This creates a Web API project. The exact generated files depend on the installed SDK template.

---

## 2\. ASP.NET MVC vs ASP.NET Web API

This is an important distinction for examinations.

| ASP.NET MVC | ASP.NET Web API |
|--------|--------|
| Used to build web applications. | Used to build HTTP services and APIs. |
| Commonly returns HTML views. | Commonly returns data such as JSON. |
| Uses Model, View and Controller. | Uses API controllers or endpoints. |
| Suitable for browser-based user interfaces. | Suitable for browser, mobile and other clients. |
| A view is an important part of its response. | A data response is generally its main purpose. |

**Remember with an example\:**

- MVC: Returns an HTML page displaying a list of students.
- Web API: Returns student information as JSON for a React or mobile application.

Modern ASP.NET Core can support both MVC views and Web APIs within the same application.

---

## 3\. ASP.NET Core

### What is ASP.NET Core?

ASP.NET Core is a free, open-source, cross-platform framework for building modern web applications and services.

It can run on\:

- Windows
- Linux
- macOS

It can be used to build web applications, APIs, cloud-based applications, IoT applications and mobile back-end services.

**Example\:** You can develop an ASP.NET Core application on your Arch Linux machine, test it locally, and deploy it to a Linux server.

### Why ASP.NET Core?

Your reference book explains several reasons.

**1\. Supports multiple platforms**

ASP.NET Core applications can run on Windows, Linux and macOS. You don't need separate applications for each operating system.

**2\. Fast**

ASP.NET Core is designed for performance and scalability. Its modular design allows applications to use only the components they need.

**3\. IoC Container**

ASP.NET Core includes a built-in Inversion of Control (IoC) container for dependency injection.

In simple words, dependency injection allows a class to receive the objects it needs instead of creating all those objects itself.

**4\. Integration with modern UI frameworks**

ASP.NET Core can work with frontend technologies such as\:

- React
- Angular
- Bootstrap
- Other JavaScript frameworks

For example, ASP.NET Core can provide the backend API while React handles the frontend.

**5\. Flexible hosting**

ASP.NET Core applications can be hosted using different web servers and hosting environments, including IIS and Apache-based setups, as well as cloud platforms.

**6\. Code sharing**

\.NET libraries can be reused across compatible .NET applications.

**7\. Side-by-side application versioning**

Different applications can use different supported .NET versions without necessarily requiring one machine-wide framework version for all applications.

**8\. Smaller deployment footprint**

The application can use the framework libraries and dependencies it needs, which can reduce deployment size.

### \.NET Core vs ASP.NET Core

This is another likely examination question.

| \.NET Core | ASP.NET Core |
|--------|--------|
| A general-purpose development platform/runtime. | A web framework built on .NET. |
| Used to build console, desktop, web and other applications. | Used to build web applications and HTTP services. |
| Provides runtime and base libraries. | Provides web-specific functionality such as routing, middleware and HTTP handling. |
| Can execute many types of .NET applications. | Runs web applications using the .NET platform. |

**Easy way to remember\:**

\.NET is the broader platform. ASP.NET Core is the web-development framework built on that platform.

Book reference: Unit 2, printed pages 116-117.

---

## 4\. Installing .NET SDK and creating an ASP.NET Core application

The reference book demonstrates installation using Visual Studio 2019 and .NET Core 3.1. That version is obsolete, so don't install it for your current development.

On your Arch Linux system, first check whether the SDK is already installed\:

```bash
dotnet --version
dotnet --info
```

If `dotnet` is not found, install the .NET SDK using the package source you use for Arch Linux. The SDK includes the tools needed to create, build and run applications.

### \.NET SDK vs .NET Runtime

This distinction is important.

| \.NET SDK | \.NET Runtime |
|--------|--------|
| Used to develop applications. | Used to run applications. |
| Includes compiler and CLI tools. | Includes components needed to execute applications. |
| Includes runtime components. | Does not include the full development toolchain. |
| Required by developers. | Often sufficient on a machine that only runs applications. |

**Example\:** As a developer, you need the SDK to create and build your ASP.NET Core project. A production server may only need the appropriate runtime if you deploy a framework-dependent application.

### Create an ASP.NET Core MVC project

Run these commands in your terminal\:

```bash
dotnet new mvc -n StudentManagement
cd StudentManagement
dotnet run
```

The commands mean\:

- `dotnet new mvc` - creates a new MVC application.
- `-n StudentManagement` - gives the project its name.
- `cd StudentManagement` - enters the project directory.
- `dotnet run` - builds and runs the application.

The terminal displays a local URL, usually something like\:

```text
https://localhost:7000
http://localhost:5000
```

Use the actual URL and port displayed in your terminal.

### Project structure

A typical ASP.NET Core MVC project contains\:

```text
StudentManagement/
│
├── Controllers/
│   └── HomeController.cs
│
├── Models/
│
├── Views/
│   └── Home/
│       └── Index.cshtml
│
├── wwwroot/
│   ├── css/
│   ├── js/
│   └── lib/
│
├── appsettings.json
├── Program.cs
└── StudentManagement.csproj
```

| Folder/File | Purpose |
|--------|--------|
| Controllers | Handles incoming requests. |
| Models | Contains application data and business-related classes. |
| Views | Contains the user interface, usually Razor/HTML. |
| wwwroot | Stores static files such as CSS, JavaScript and images. |
| appsettings.json | Stores application configuration. |
| Program.cs | Configures and starts the application. |
| `.csproj` | Contains project configuration and dependencies. |

### Create an ASP.NET Core Web API project

You can also create an API project separately\:

```bash
dotnet new webapi -n StudentApi
cd StudentApi
dotnet run
```

This is the modern equivalent of the book's Web API project creation exercise.

---

## 5\. Compilation and execution of .NET applications

Your reference book discusses this topic under\:

**Compilation and Execution of .NET Applications: CLI, MSIL and CLR**

You have already studied this in Unit 1, but let's connect it to the ASP.NET Core chapter.

### What happens when a C\# program runs?

**1\. C\# Source Code**

Program.cs

**2\. C\# Compiler**

Compiles source code

**3\. MSIL / CIL + Metadata**

Intermediate language stored in an assembly

**4\. CLR**

Loads and manages the application

**5\. JIT Compiler**

Converts intermediate code into native machine code

**6\. CPU Executes the Program**

### Important terms

**CLI - Common Language Infrastructure**

It is the standard that defines how .NET languages and their runtime environment work together. It supports language interoperability.

Be careful: the book also uses CLI to mean **Command-Line Interface** when discussing the `dotnet` command. The abbreviation has two meanings depending on context.

**MSIL - Microsoft Intermediate Language**

An intermediate instruction set generated by a .NET compiler. It is also commonly called IL or CIL.

**CLR - Common Language Runtime**

The execution environment responsible for running managed .NET code. It provides services such as memory management, garbage collection, exception handling and JIT compilation.

**JIT - Just-In-Time Compiler**

Converts intermediate language into native machine instructions when required for execution.

### Managed vs unmanaged code

- Managed code runs under the control of the CLR.
- Unmanaged code runs outside the CLR's management, typically as native code.

The CLR manages important runtime services for managed code, including garbage collection.

---

## 6\. .NET CLI - Command-Line Interface

The book's final practical section explains the .NET CLI.

The .NET CLI is a cross-platform command-line tool used to create, restore, build, run, test and publish .NET applications.

It is especially useful for you because you use Arch Linux and VS Code.

### Basic command structure

```bash
dotnet <command> <arguments> <options>
```

For example\:

```bash
dotnet new console -n HelloWorld
```

Here\:

- `dotnet` is the command-line tool.
- `new` is the command.
- `console` is the template.
- `-n HelloWorld` is the project name.

### Important .NET CLI commands

The book lists the following commands and their purposes\:

| Command | Purpose |
|--------|--------|
| `dotnet new` | Creates a new project. |
| `dotnet restore` | Restores project dependencies. |
| `dotnet build` | Builds the project. |
| `dotnet run` | Builds and runs the application. |
| `dotnet publish` | Prepares an application for deployment. |
| `dotnet test` | Executes unit tests. |
| `dotnet clean` | Cleans build output. |
| `dotnet pack` | Creates a NuGet package. |
| `dotnet --help` | Displays command help. |
| `dotnet --version` | Displays the installed SDK version. |

The book also discusses project modification commands\:

| Command | Purpose |
|--------|--------|
| `dotnet add package` | Adds a NuGet package. |
| `dotnet add reference` | Adds a project-to-project reference. |
| `dotnet remove package` | Removes a package. |
| `dotnet remove reference` | Removes a project reference. |

### Practical example: Create and run a console application

Let's follow the book's Hello World exercise using modern .NET.

```bash
mkdir hwapp
cd hwapp
dotnet new console
```

This creates a console application.

The generated project contains a `Program.cs` file. In modern .NET, it may look like this\:

```csharp
Console.WriteLine("Hello World!");
```

Now run\:

```bash
dotnet run
```

Output\:

```text
Hello World!
```

You can also run the steps individually\:

```bash
dotnet restore
dotnet build
dotnet run
```

**Understand the difference\:**

- `restore` downloads/resolves dependencies.
- `build` compiles the project.
- `run` builds if necessary and executes the application.
- `publish` prepares the application for deployment.

### What is a `.csproj` file?

A `.csproj` file is the project configuration file of a C\# project.

For example, a modern project might contain\:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
  </PropertyGroup>

</Project>
```

The important elements are\:

- `Project` - defines the project and its SDK.
- `OutputType` - specifies the output type, such as an executable.
- `TargetFramework` - specifies the .NET version targeted by the project.

The exact target framework depends on the SDK you have installed. The above is an illustrative modern example, not the .NET Core 2.0 configuration shown in your book.

---

## 7\. Unit 2 - Important examination questions

Your reference book ends Unit 2 with these discussion exercises. Prioritize them for revision.

(From the reference book)

1. What is .NET Core? Write down the characteristics of .NET Core.
2. What is the difference between .NET Core and .NET Framework?
3. Describe Mono.
4. What is ASP.NET Web Forms? Write down its features.
5. Explain the Model, Controller and View in MVC.
6. Define ASP.NET Web API and write its characteristics.
7. Write down the differences between ASP.NET Web API and ASP.NET MVC.
8. Define ASP.NET Core and explain its characteristics.
9. Define\:
   
   - CLR
   - MSIL
   - CLI

### Additional questions to practise

These connect the textbook with practical development\:

1. Differentiate between .NET SDK and .NET Runtime.
2. Explain the steps involved in creating an ASP.NET Core MVC application.
3. What is the .NET CLI? Explain any five CLI commands.
4. Explain the compilation and execution process of a .NET application.
5. What is the difference between MVC and Web API? Give examples.

## 8\. Quick revision test

Try answering these mentally. You don't need to send me your answers before moving forward.

**Unit 2 practice** / answered

(Unit 2 completed)

You have now covered the main topics in Unit 2\:

- \.NET Framework, .NET Core and ASP.NET
- ASP.NET Web Forms
- ASP.NET MVC and its architecture
- ASP.NET Web API
- ASP.NET Core and its advantages
- \.NET SDK and Runtime
- CLR, MSIL and CLI
- \.NET CLI commands
- Creating and running MVC, Web API and console projects

**Next: Unit 3 - HTTP and ASP.NET Core.**

We'll study HTTP fundamentals, request and response, HTTP methods, status codes, the ASP.NET Core request pipeline and middleware. These concepts are essential before moving into MVC application development.

## Response:
11/28/2026, 8:26:18 PM · gpt-6

> **Locating Unit 3 Source Files**
>
>
> **Located, extracted, and analyzed Unit 3 source files and PDF pages**
>
> 
>
> Worked for 2m 28s

# Unit 3 - HTTP and ASP.NET Core

Let's begin Unit 3 using your reference book, starting at printed page 130.

This unit connects two important ideas\:

1. **HTTP\:** How a browser and web server communicate.
2. **ASP.NET Core\:** How a web application receives a request, processes it and sends a response.

Think of a website as a restaurant\:

- The browser is the customer.
- The HTTP request is the customer's order.
- The ASP.NET Core application is the kitchen.
- The HTTP response is the prepared food.

---

## 1\. Introduction to HTTP

### What is HTTP?

**HTTP (Hypertext Transfer Protocol)** is an application-layer protocol used for communication between clients and servers over a network.

It defines how a client sends a request to a server and how the server returns a response.

For example, when you visit\:

```text
https://example.com
```

Your browser sends an HTTP request to the server. The server processes the request and returns an HTTP response, often containing HTML.

### What is a client?

A client is a program or device that requests a service or resource from a server.

Examples\:

- Web browser
- Mobile application
- Desktop application
- Another web application

### What is a server?

A server is a computer or software application that receives client requests, processes them and returns responses.

For example, when you visit a student portal, the browser requests a page from the web server. The server may retrieve student details from a database and return the page.

## 2\. How does an HTTP web request work?

Your reference book explains this process using a five-step diagram (printed page 132).

1. **User requests a web page by URL**
   
   The user enters a website address in the browser.
   
   Example: `https://example.com/students`
2. **Browser sends an HTTP request to the server**
   
   The browser sends a request over the network.
3. **Server interprets the request and generates appropriate HTML**
   
   The server processes the request and prepares the required resource.
4. **Server sends an HTTP response back to the browser**
   
   The response may contain HTML, an image, JavaScript, CSS or other data.
5. **Browser renders the HTML on the page**
   
   The browser displays the resulting webpage to the user.

An important detail: a webpage may reference CSS, JavaScript, images and other files. The browser can send additional HTTP requests to retrieve those resources.

### Example

Suppose you visit\:

```text
https://college.edu/students
```

The browser sends a request for `/students`\.

The server processes it and may return\:

```html
<html>
<body>
    <h1>Student List</h1>
    <p>Welcome to the college portal.</p>
</body>
</html>
```

The browser interprets the HTML and displays the page.

---

## 3\. HTTP Request and Response Message Format

This is one of the central topics in this unit.

HTTP communication consists of two main messages\:

- HTTP Request
- HTTP Response

### A. HTTP Request

An HTTP request is a message sent by a client to a server to request a resource or perform an operation.

A typical HTTP request contains\:

1. Request line
2. Headers
3. Blank line
4. Optional message body

Example\:

```http
GET /students HTTP/1.1
Host: example.com
Accept: text/html
User-Agent: Mozilla/5.0
```

Let's understand each part.

**1\. Request line**

```http
GET /students HTTP/1.1
```

It contains three parts\:

| Part | Meaning |
|--------|--------|
| GET | HTTP method |
| /students | Requested resource/path |
| HTTP/1.1 | HTTP protocol version |

**2\. Request headers**

```http
Host: example.com
Accept: text/html
User-Agent: Mozilla/5.0
```

Headers provide additional information about the request.

- `Host`\: identifies the target host.
- `Accept`\: indicates the response formats the client can accept.
- `User-Agent`\: identifies the client software.

**3\. Blank line**

Separates the headers from the optional request body.

**4\. Request body**

The body contains data sent to the server, commonly with POST or PUT requests.

Example\:

```http
POST /students HTTP/1.1
Host: example.com
Content-Type: application/json

{
  "name": "Ram",
  "age": 22
}
```

Here, the client sends student data to the server.

### B. HTTP Response

An HTTP response is a message sent by a server back to a client after processing a request.

It normally contains\:

1. Status line
2. Headers
3. Blank line
4. Optional response body

Example\:

```http
HTTP/1.1 200 OK
Content-Type: text/html

<html>
<body>
    <h1>Welcome!</h1>
</body>
</html>
```

**1\. Status line**

```http
HTTP/1.1 200 OK
```

It contains\:

- HTTP version
- Status code
- Reason phrase

**2\. Response headers**

```http
Content-Type: text/html
```

This tells the browser that the response body contains HTML.

**3\. Blank line**

Separates headers from the response body.

**4\. Response body**

Contains the actual returned content, such as HTML, JSON, an image or other data.

### Request vs Response

| HTTP Request | HTTP Response |
|--------|--------|
| Sent by client. | Sent by server. |
| Requests a resource or operation. | Provides the result. |
| Contains a request method. | Contains a status code. |
| Uses request headers. | Uses response headers. |
| May contain a request body. | May contain a response body. |

---

## 4\. How does ASP.NET Core process a request?

Now let's look at what happens inside ASP.NET Core after the browser sends an HTTP request.

Your reference book explains this on printed pages 133-134.

### Important components

**1\. Reverse proxy**

A reverse proxy is a server that receives incoming client requests and forwards them to the appropriate application server.

Examples mentioned in the book\:

- IIS (commonly on Windows)
- NGINX
- Apache

**2\. Kestrel web server**

Kestrel is the built-in, cross-platform web server used by ASP.NET Core applications.

Its responsibilities include\:

- Receiving HTTP requests.
- Creating an internal representation of the request.
- Passing the request into the ASP.NET Core application.
- Sending the generated response back.

**3\. HttpContext**

`HttpContext` represents the current HTTP request and response.

It provides information such as\:

- Request URL and path
- HTTP method
- Request headers
- Request body
- Response status code
- Response headers
- Response body

**4\. Application logic**

The application processes the request. It may validate input, check login details, retrieve data, perform calculations or generate HTML.

### Complete request-processing flow

**Browser / Client**

**Reverse Proxy**

IIS / NGINX / Apache

**Kestrel Web Server**

Receives the HTTP request

**ASP.NET Core Middleware Pipeline**

**Application Logic**

Processes the request and generates a response

**Response returns through the web server and proxy**

**Browser receives the HTTP response**

The important point is that the browser still sees a normal HTTP request and response. The reverse proxy, Kestrel and middleware are internal server-side details.

### Why use both a reverse proxy and Kestrel?

Your book explains two main benefits\:

1. **Separation of responsibilities\:** Kestrel focuses on processing HTTP requests and generating responses, while the reverse proxy handles the connection from the internet and can provide additional protection.
2. **Flexibility\:** The same ASP.NET Core application can use Kestrel behind different reverse proxies without changing its application logic.

Note: Modern ASP.NET Core applications can also run Kestrel directly without a separate reverse proxy in suitable environments.

---

## 5\. Common Web Application Architectures

Your reference book moves from HTTP processing into application architecture on printed pages 134-141.

This is important because a web application is not just a collection of pages. It contains different types of logic, and we need to organize that logic properly.

### What is a monolithic application?

A monolithic application is an application in which its main functionality is developed and deployed as one unit.

For example, a student management system may contain\:

- User interface
- Student management
- Authentication
- Business logic
- Database access

In a monolithic architecture, these parts are generally packaged and deployed together as one application.

**Example\:**

**Student Management System**

User Interface

Business Logic

Data Access Logic

One application deployment

The book calls an application with all its logic in one project an **all-in-one application**\.

Its main characteristics are\:

- The entire application logic is in a single project.
- It is compiled into a single assembly.
- It is deployed as a single unit.

### Advantages of a monolithic application

- Easy to start developing.
- Simple project structure for small applications.
- Simple deployment process.
- Suitable for small and many internal applications.

### Disadvantages

- As the application grows, the codebase becomes more complex.
- Different responsibilities can become mixed together.
- Changes in one area may affect other areas.
- Large applications can become difficult to maintain and test.

**Important\:** Monolithic does not automatically mean badly designed. A monolithic application can still have well-separated layers and clean code.

---

## 6\. What are layers?

A layer is a logical division of an application based on its responsibilities.

The purpose of layers is to organize code so that each part has a clear job.

Your book describes several benefits\:

1. **Code reuse\:** Common functionality can be reused across the application.
2. **Separation of concerns\:** Each layer has its own responsibility.
3. **Encapsulation\:** Internal implementation details can be hidden.
4. **Maintainability\:** Changes can be made in one layer with less impact on others.
5. **Testability\:** Individual parts can be tested more easily.

### Traditional N-Layer Architecture

The reference book presents three common layers\:

**1\. User Interface (UI)**

Presentation Layer

Displays information and accepts user input

**2\. Business Logic Layer (BLL)**

Processes business rules and application operations

**3\. Data Access Layer (DAL)**

Communicates with the database

**Database**

Let's understand each layer with a student registration example.

### 1\. User Interface Layer (UI)

This is the part that users interact with.

Responsibilities\:

- Displaying forms and pages.
- Accepting user input.
- Showing results and error messages.
- Sending requests to the business logic.

Example: A student registration form that accepts a student's name and email.

In ASP.NET Core MVC, controllers and views are commonly part of the presentation layer.

### 2\. Business Logic Layer (BLL)

This layer contains the application's business rules.

Responsibilities\:

- Validating business conditions.
- Processing application operations.
- Applying rules before saving or retrieving information.

Example: A college may require a student to be at least 16 years old before registration.

That rule belongs in the business logic, not in the database presentation code.

### 3\. Data Access Layer (DAL)

This layer communicates with the database.

Responsibilities\:

- Inserting records.
- Retrieving records.
- Updating records.
- Deleting records.

Example: Saving a new student's information into a database using Entity Framework Core or ADO.NET.

### Example of how layers work together

Suppose a user registers a new student.

1. UI accepts the student's information.
2. BLL checks whether the student satisfies the registration rules.
3. DAL saves the student into the database.
4. BLL receives the result.
5. UI displays a success or error message.

**Remember\:** UI → BLL → DAL → Database.

In the traditional architecture described in your book, the UI communicates with the BLL, and the BLL communicates with the DAL. The UI should not directly access the database.

---

## 7\. Clean Architecture

Your reference book introduces Clean Architecture on printed pages 139-141.

Clean Architecture is an approach to organizing an application so that its most important business logic does not depend directly on external technologies such as databases, web frameworks or third-party services.

It is also associated with names such as\:

- Onion Architecture
- Hexagonal Architecture
- Ports-and-Adapters Architecture

### Main idea

The business logic should be at the center of the application. Infrastructure details should depend on the core, rather than the core depending on infrastructure details.

For example\:

Suppose your student management application initially uses SQL Server. Later, you decide to use PostgreSQL.

If your business logic depends heavily on SQL Server-specific implementation, changing the database can be difficult.

With Clean Architecture, you define interfaces in the application core and put database-specific implementations in the infrastructure layer. This makes replacing the database implementation easier.

### Main components

**1\. Application Core**

Contains important application functionality, such as\:

- Entities
- Interfaces
- Domain services
- Business rules

**2\. Infrastructure Layer**

Contains implementation details, such as\:

- Database access
- Repository implementations
- External APIs
- Email services
- File storage

**3\. User Interface Layer**

Contains the application's user-facing functionality, such as\:

- Controllers
- Views
- View models

**Clean Architecture - simplified**

**User Interface**

**Application Core**

**Entities and Interfaces**

**Infrastructure and External Services**

Conceptual illustration: the key principle is that dependencies point inward toward the application core.

### Traditional N-Layer vs Clean Architecture

| Traditional N-Layer | Clean Architecture |
|--------|--------|
| UI depends on BLL, BLL depends on DAL. | Dependencies are directed toward the application core. |
| Business logic can depend on data-access implementation details. | Business logic depends on abstractions such as interfaces. |
| Replacing infrastructure may require changes to business logic. | Infrastructure implementations can be replaced more easily. |
| Testing may require a real database. | Core business logic can be tested independently. |

### What is Dependency Inversion?

Dependency Inversion is a principle that says high-level modules should not depend directly on low-level modules. Both should depend on abstractions.

For example\:

- High-level module: Student registration service.
- Low-level module: SQL database repository.
- Abstraction: `IStudentRepository` interface.

The service depends on the interface, not directly on the SQL database implementation.

ASP.NET Core's dependency injection system helps connect these implementations at runtime.

This is also why the book discusses dependency injection in its Clean Architecture section.

---

## 8\. Scaling a Web Application

The book also introduces scaling in its discussion of application architecture and deployment (printed pages 138-139).

Scaling means increasing the resources or application instances available to handle more users and requests.

### A. Scaling up (Vertical scaling)

Scaling up means increasing the resources of an existing server.

For example\:

- Increasing CPU.
- Increasing RAM.
- Increasing disk capacity.

[![Vertical vs. Horizontal Scaling: A Comprehensive Guide for Developers](https://images.openai.com/static-rsc-4/uqYHSZ7J9p5O3DRZfsit8OpTGbZxg4GqTSNa6VIuK0Hj-1bafdz7u3wqevDTTPe72cZ9F5yU34xArIcTgLdJrbjjpudAPFW7l2exjvjYYCCVCTPt-ehXfyY1g_USuyFXDgV0pEWrg9BfNgm3EFazIzmvB6aEwQLggq1nHKvYkBvaQv-Z0728tNIeC0IPRxkk?purpose=fullsize)](https://www.linkedin.com/pulse/vertical-vs-horizontal-scaling-comprehensive-guide-ritesh-chopade-6a2if)

### B. Scaling out (Horizontal scaling)

Scaling out means adding more application instances or servers to handle incoming requests.

For example, instead of running one application server, you run three instances.

A load balancer distributes requests among them.

[![How to Scale a System from 0 to 10 million+ Users](https://images.openai.com/static-rsc-4/zep9ynLcNg95N6b7gjyp8CXfL8KDocHX7aEwBs9CTIfH1mN2Fb-I9WBR9svWksKU9fftzdX7PHdEwLzq-JDxcKtWL8Ob8sxnbrbDRVnngs3JORZsZfC3z4wsdyNQ0ZwOS4OULr5D0vmng_HGK5UReAiBJGFNKZwg6qffcsQyekx2QvK0JlFvVnzQRQ6C3Ba1?purpose=fullsize)](https://blog.algomaster.io/p/scaling-a-system-from-0-to-10-million-users)

| Scaling up | Scaling out |
|--------|--------|
| Adds resources to one server. | Adds more servers or instances. |
| Vertical scaling. | Horizontal scaling. |
| Limited by the maximum capacity of one machine. | Can support growth by adding instances. |
| Example: 8 GB RAM to 32 GB RAM. | Example: 1 server to 3 servers. |

**Load balancer\:** A load balancer distributes incoming requests across multiple application instances.

---

## 9\. Unit 3 - What you should remember

We have covered the first major part of your reference book's Unit 3.

| Topic | Importance |
|--------|--------|
| HTTP request and response | Very important |
| HTTP message format | Very important |
| HTTP request processing | Very important |
| Kestrel and reverse proxy | Important |
| Monolithic application | Important |
| Traditional N-Layer architecture | Very important |
| Clean Architecture | Important |
| Scaling up vs scaling out | Important |

### Examination questions

1. Define HTTP. Explain how an HTTP web request works.
2. Explain the format of an HTTP request message.
3. Explain the format of an HTTP response message.
4. Explain how ASP.NET Core processes an HTTP request.
5. What is Kestrel? Explain the role of a reverse proxy.
6. What is a monolithic application? Explain its advantages and disadvantages.
7. Explain the traditional N-Layer architecture with a suitable diagram.
8. What is Clean Architecture? Explain its major components.
9. Differentiate between traditional N-Layer architecture and Clean Architecture.
10. Differentiate between scaling up and scaling out.

**Next lesson\:** We'll continue Unit 3 with the remaining topics from the reference book, including architecture details and the ASP.NET Core application model. After that, we'll move into Unit 4, the largest unit in your syllabus: Creating ASP.NET Core MVC Applications.

## Response:
11/28/2026, 8:39:24 PM · gpt-6

> **Inspected remaining Unit 3 pages and located source files**
>
> 
>
> **Listing Mounted Files and Extracted Contents**
>
>
> **Inspected mounted files and analyzed multiple images**
>
> 
>
> Worked for 2m 35s

# Unit 3 - HTTP and ASP.NET Core (continued)

We have already covered HTTP messages, request processing, common web architectures, N-Layer Architecture and Clean Architecture. Now let's finish the remaining topics from your reference book\:

1. MVC design pattern in detail.
2. ASP.NET Core MVC features.
3. ASP.NET Core project structure and conventions.
4. How the textbook's older project structure maps to modern .NET.

## 1\. MVC Design Pattern

MVC stands for **Model-View-Controller**\. It is a software design pattern used to separate an application's user interface into three interconnected components.

The main purpose is **Separation of Concerns (SoC)**\: each component has a different responsibility.

Your reference book explains this on printed pages 144-145.

### The three components

**1\. Model**

The Model represents the application's data and business logic.

Responsibilities\:

- Defines the data the application works with.
- Contains properties and, where appropriate, business rules.
- Represents information retrieved from or saved to a database.
- Provides data required by the View.

Example: A `Student` model containing student ID, name and age.

**2\. View**

The View is responsible for displaying the user interface.

Responsibilities\:

- Displays data to the user.
- Defines how information should look.
- Uses HTML, CSS and Razor syntax in ASP.NET Core MVC.
- Presents data supplied by the Controller.

Example: A webpage displaying a list of students.

**3\. Controller**

The Controller handles incoming requests and controls the application flow.

Responsibilities\:

- Receives HTTP requests.
- Processes user input.
- Interacts with Models or application services.
- Selects an appropriate View.
- Sends the response back to the client.

Example: A `StudentController` that retrieves student records and returns a View.

### MVC architecture diagram

**User / Browser**

HTTP request

**Controller**

Receives request and coordinates work

**Model**

Data and business logic

**View**

User interface

Rendered HTML response

**User / Browser**

The diagram is simplified. In the actual MVC pattern, the Controller selects and supplies data to the View, and the View uses the Model's data to generate the response.

### How MVC works - complete execution flow

Imagine a user visits\:

```text
https://college.com/books
```

The application needs to display a list of books.

1. The browser sends an HTTP GET request to `/books`\.
2. The routing system identifies the appropriate controller and action.
3. `BookController` receives the request.
4. The controller retrieves the list of books from the Model or a service.
5. The controller passes the data to the View.
6. The View uses Razor to generate HTML.
7. ASP.NET Core sends the HTML response to the browser.
8. The browser renders the book list.

**Important\:** The Model does not need to know anything about the HTTP request or Controller. The View is responsible for presentation, while the Controller coordinates the request.

### Why use MVC?

1. **Separation of concerns\:** Separates data, user interface and request handling.
2. **Maintainability\:** Each component can be modified independently.
3. **Testability\:** Controllers and business logic can be tested separately.
4. **Reusability\:** Models and application logic can be reused.
5. **Parallel development\:** Different developers can work on Models, Views and Controllers.
6. **Extensibility\:** The application can be expanded more easily.

---

## 2\. ASP.NET Core MVC

### What is ASP.NET Core MVC?

According to your reference book, ASP.NET Core MVC is a lightweight, open-source, highly testable presentation framework optimized for ASP.NET Core.

It provides a pattern-based approach to building dynamic websites and web applications with separation of concerns.

It supports test-driven development (TDD) and modern web standards.

### Features of ASP.NET Core MVC

Your textbook lists these features on printed pages 150-154. Let's understand each one.

#### 1\. Routing

Routing maps incoming URLs to controller actions or other endpoints.

For example\:

```text
/students
```

May map to\:

```csharp
StudentController.Index()
```

Routing allows developers to define meaningful URL patterns rather than exposing physical file paths.

ASP.NET Core supports\:

- Conventional routing
- Attribute routing

#### 2\. Model Binding

Model binding automatically converts data from an HTTP request into C\# parameters or model objects.

For example, suppose a user submits\:

```text
/students/details/10
```

A controller action can receive the ID\:

```csharp
public IActionResult Details(int id)
{
    return Content($"Student ID: {id}");
}
```

ASP.NET Core extracts `10` from the route and assigns it to the `id` parameter.

This saves developers from manually extracting and converting request values.

#### 3\. Model Validation

Model validation checks whether submitted data satisfies specified validation rules.

For example\:

```csharp
using System.ComponentModel.DataAnnotations;

public class Student
{
    [Required]
    public string Name { get; set; } = "";

    [Range(16, 60)]
    public int Age { get; set; }
}
```

Here\:

- `[Required]` ensures that a name is supplied.
- `[Range(16, 60)]` ensures that the age is within the specified range.

A controller can check\:

```csharp
if (ModelState.IsValid)
{
    // Process valid data
}
else
{
    // Return the form with validation errors
}
```

ASP.NET Core MVC supports validation on the server. Client-side validation can also be enabled using validation scripts.

#### 4\. Dependency Injection

Dependency Injection (DI) is a technique in which a class receives the objects it needs from an external provider rather than creating those objects itself.

ASP.NET Core has built-in dependency injection support.

For example, a controller can receive a service through its constructor\:

```csharp
public class StudentController : Controller
{
    private readonly IStudentService _service;

    public StudentController(IStudentService service)
    {
        _service = service;
    }
}
```

The framework supplies the registered `IStudentService` implementation when it creates the controller.

We'll study DI in more detail in Unit 4.

#### 5\. Filters

Filters allow developers to execute code before or after particular stages of MVC request processing.

They are useful for cross-cutting concerns such as\:

- Authorization
- Exception handling
- Logging
- Result processing

Example\:

```csharp
[Authorize]
public class AccountController : Controller
{
}
```

The `[Authorize]` attribute restricts access to authorized users, according to the configured authentication and authorization system.

#### 6\. Areas

Areas help divide a large MVC application into smaller functional sections.

For example, an e-commerce website might contain\:

- Admin
- Customer
- Products
- Orders

Each area can have its own Controllers, Views and Models.

This helps organize large applications.

#### 7\. Web APIs

ASP.NET Core MVC also supports building Web APIs.

An API can return JSON or XML data instead of rendering an HTML View.

For example\:

```csharp
[HttpGet]
public IActionResult GetStudents()
{
    return Ok(new[]
    {
        new { Id = 1, Name = "Ram" },
        new { Id = 2, Name = "Sita" }
    });
}
```

This returns an HTTP 200 response containing JSON data.

#### 8\. Testability

ASP.NET Core MVC supports unit and integration testing.

Dependency injection and interface-based design make it easier to replace real dependencies with test implementations.

#### 9\. Razor View Engine

Razor is a markup syntax that allows C\# code to be embedded in HTML templates.

Example\:

```cshtml
<h1>Student List</h1>

@for (int i = 1; i <= 3; i++)
{
    <p>Student @i</p>
}
```

Output\:

```html
<h1>Student List</h1>
<p>Student 1</p>
<p>Student 2</p>
<p>Student 3</p>
```

Razor is used to generate dynamic HTML on the server.

#### 10\. Strongly Typed Views

A strongly typed View is associated with a specific model type.

Example\:

```cshtml
@model Student

<h1>@Model.Name</h1>
<p>Age: @Model.Age</p>
```

The View receives a `Student` object and accesses its properties through `Model`\.

This provides compile-time type checking and better editor support.

#### 11\. Tag Helpers

Tag Helpers allow server-side C\# code to participate in generating HTML elements in Razor Views.

Example\:

```cshtml
<a asp-controller="Student"
   asp-action="Index">
   View Students
</a>
```

This generates a link to the `Index` action of `StudentController`\.

Tag Helpers make Razor markup more readable and HTML-friendly.

#### 12\. View Components

View Components package reusable rendering logic and presentation.

They are similar to Partial Views, but can also contain associated logic.

Example uses\:

- Shopping cart summary
- Navigation menu
- Recently viewed products
- Sidebar widgets

### Feature revision table

| Feature | Main purpose |
|--------|--------|
| Routing | Maps URLs to endpoints |
| Model Binding | Converts request data into C\# objects |
| Model Validation | Checks submitted data |
| Dependency Injection | Supplies required dependencies |
| Filters | Runs code at selected MVC stages |
| Areas | Organizes large applications |
| Web APIs | Creates HTTP services |
| Testability | Supports testing |
| Razor | Generates dynamic HTML |
| Strongly Typed Views | Uses a specific model type |
| Tag Helpers | Generates HTML through server-side code |
| View Components | Reuses rendering logic |

---

## 3\. ASP.NET Core Projects and Conventions

Your reference book explains project structure on printed pages 146-149.

A project structure is the organization of folders and files in an application. Conventions are predefined naming and organization rules followed by the framework.

Following conventions helps developers understand, maintain and extend applications.

### A. Default ASP.NET Core project structure

The textbook shows an older ASP.NET Core project created using Visual Studio.

Its structure looks like this\:

```text
MyFirstCoreApp/
│
├── Dependencies/
├── Properties/
│   └── launchSettings.json
│
├── wwwroot/
│
├── Program.cs
├── Startup.cs
└── MyFirstCoreApp.csproj
```

Let's understand the important files and folders.

| File/folder | Purpose |
|--------|--------|
| Dependencies | Contains references and dependencies required by the project. |
| Properties | Contains project-related configuration. |
| `launchSettings.json` | Defines local development launch profiles and environment settings. |
| `wwwroot` | Stores static files such as CSS, JavaScript and images. |
| `Program.cs` | Entry point of the application. |
| `Startup.cs` | Configures application services and the HTTP request pipeline in the older hosting model. |
| `.csproj` | Contains project configuration, target framework and package references. |

### B. What is the `.csproj` file?

The `.csproj` file is the C\# project configuration file.

It defines information such as\:

- Target framework
- Project SDK
- Package references
- Build properties
- Project dependencies

The textbook shows an older project file containing package references.

A modern example might look like\:

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>

</Project>
```

The target framework should match the SDK you actually have installed. This is an illustrative example.

### C. Dependencies

Dependencies are external libraries, packages or project references required by an application.

For example, an ASP.NET Core project may use\:

- ASP.NET Core framework libraries
- Entity Framework Core
- Logging libraries
- Third-party NuGet packages

NuGet is the package management system used by .NET.

You can add a package using\:

```bash
dotnet add package PackageName
```

### D. Properties and launchSettings.json

The textbook describes the `Properties` folder and its `launchSettings.json` file.

This file contains launch profiles for local development.

For example, it can configure\:

- Application URLs
- Development environment
- Launch commands
- Local debugging settings

A simplified example\:

```json
{
  "profiles": {
    "StudentManagement": {
      "commandName": "Project",
      "applicationUrl": "http://localhost:5000",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

When you run\:

```bash
dotnet run
```

the application can use the launch profile, depending on how it is started.

### E. wwwroot folder

`wwwroot` is the web root directory of an ASP.NET Core application.

It contains static files that the browser can request directly.

Example\:

```text
wwwroot/
│
├── css/
│   └── site.css
│
├── js/
│   └── site.js
│
└── images/
    └── logo.png
```

For example, the browser can request\:

```text
/css/site.css
```

The application serves that file as a static resource when static file handling is configured.

**Important\:** Don't put confidential files, database credentials or private application code inside `wwwroot`\. Files in this folder are intended to be publicly accessible.

---

## 4\. Startup.cs - Textbook Approach

This is particularly important because your reference book uses the older hosting model, while your installed SDK uses the modern hosting model.

In older ASP.NET Core applications, startup configuration was generally separated into two methods in `Startup.cs`\.

### A. ConfigureServices()

`ConfigureServices()` registers the services that the application needs.

Examples\:

- MVC services
- Database services
- Authentication services
- Application services

Example from the older hosting model\:

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddControllersWithViews();
}
```

Here\:

- `IServiceCollection` represents the collection of registered services.
- `AddControllersWithViews()` registers services required for MVC controllers and Views.

### B. Configure()

`Configure()` defines the HTTP request-processing pipeline by adding middleware.

Example\:

```csharp
public void Configure(IApplicationBuilder app)
{
    app.UseStaticFiles();

    app.UseRouting();

    app.UseEndpoints(endpoints =>
    {
        endpoints.MapControllerRoute(
            name: "default",
            pattern: "{controller=Home}/{action=Index}/{id?}");
    });
}
```

Let's understand the middleware configuration\:

- `UseStaticFiles()` enables serving static files.
- `UseRouting()` enables endpoint routing.
- `UseEndpoints()` maps requests to endpoints.
- `MapControllerRoute()` defines the conventional MVC route.

### C. Older Program.cs

In the older hosting model, `Program.cs` creates and runs the web host.

A simplified textbook-style example\:

```csharp
public class Program
{
    public static void Main(string[] args)
    {
        CreateWebHostBuilder(args).Build().Run();
    }

    public static IWebHostBuilder CreateWebHostBuilder(
        string[] args)
    {
        return WebHost.CreateDefaultBuilder(args)
            .UseStartup<Startup>();
    }
}
```

Understand the sequence\:

1. `Main()` is the entry point.
2. `CreateWebHostBuilder()` creates the web host builder.
3. `UseStartup<Startup>()` tells the host to use the `Startup` class.
4. `Build()` creates the web host.
5. `Run()` starts the application.

### Older hosting model - complete relationship

**Program.cs**

Creates and runs the web host

**Startup.cs**

**ConfigureServices()**

Registers services

**Configure()**

Configures middleware pipeline

Remember\:

- `ConfigureServices()` → What services does the application need?
- `Configure()` → How should HTTP requests be processed?

---

## 5\. Modern .NET - Same configuration in Program.cs

In modern .NET, the minimal hosting model combines the responsibilities previously handled by `Program.cs` and `Startup.cs`\.

You generally don't need a separate `Startup.cs` file.

### Modern Program.cs

This is a complete basic MVC application startup configuration\:

```csharp
var builder = WebApplication.CreateBuilder(args);

// Register MVC services
builder.Services.AddControllersWithViews();

// Build the application
var app = builder.Build();

// Configure middleware
if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Home/Error");
    app.UseHsts();
}

app.UseHttpsRedirection();

app.UseStaticFiles();

app.UseRouting();

app.UseAuthorization();

// Configure conventional routing
app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");

// Start the application
app.Run();
```

### Understand it step by step

**Step 1: Create the builder**

```csharp
var builder = WebApplication.CreateBuilder(args);
```

Creates a builder that provides configuration, logging, hosting and dependency injection services.

**Step 2: Register services**

```csharp
builder.Services.AddControllersWithViews();
```

Registers services required for MVC controllers and Razor Views.

**Step 3: Build the application**

```csharp
var app = builder.Build();
```

Creates the application using the registered configuration and services.

**Step 4: Configure middleware**

```csharp
app.UseStaticFiles();
app.UseRouting();
app.UseAuthorization();
```

These middleware components participate in processing incoming HTTP requests.

**Step 5: Configure routing**

```csharp
app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");
```

This defines the default conventional MVC route.

For example\:

```text
/students/details/5
```

Can map to\:

```text
StudentController → Details(5)
```

**Step 6: Start the application**

```csharp
app.Run();
```

Starts the web application and waits for incoming requests.

### Old vs modern ASP.NET Core hosting model

| Older textbook approach | Modern .NET approach |
|--------|--------|
| `Startup.cs` | Usually no separate Startup file |
| `ConfigureServices()` | `builder.Services` |
| `Configure()` | Middleware configuration using `app` |
| `IWebHostBuilder` | `WebApplicationBuilder` |
| `UseStartup<Startup>()` | Configuration directly in `Program.cs` |
| `Build().Run()` on web host | `builder.Build()` followed by `app.Run()` |

(Exam tip)

The concepts have not disappeared. Service registration and middleware configuration still exist. Modern .NET mainly changes where and how they are configured.

---

## 6\. Practical: Create and run an MVC application on Arch Linux

Let's connect these concepts with your actual development environment: Arch Linux, VS Code and the .NET CLI.

### Step 1 - Create the project

```bash
dotnet new mvc -n Unit3MvcDemo
cd Unit3MvcDemo
```

### Step 2 - Explore the structure

```bash
find . -maxdepth 2 -type f | sort
```

You should see files and folders such as\:

```text
Controllers/
Models/
Views/
wwwroot/
Program.cs
appsettings.json
Unit3MvcDemo.csproj
```

The project may also contain additional files and folders.

### Step 3 - Run the project

```bash
dotnet run
```

Open the URL printed by the terminal in your browser.

### Step 4 - Understand the request

Visit the default home page.

The framework uses the configured route to identify the Home controller and its Index action, then renders the corresponding View.

You can inspect\:

```text
Controllers/HomeController.cs
Views/Home/Index.cshtml
Program.cs
```

This is a practical demonstration of MVC and ASP.NET Core project conventions.

---

## 7\. Unit 3 - Final examination revision

(Unit 3 completed)

### Important questions directly from your reference book

The discussion exercise at the end of Unit 3 (printed page 158) asks\:

1. What are the features provided by ASP.NET Core?
2. What are the advantages of ASP.NET Core over ASP.NET?
3. What is routing in ASP.NET Core?
4. What are the various JSON files available in ASP.NET Core?
5. How does ASP.NET Core process a request?
6. Explain the common web application architectures.
7. Explain Clean Architecture.
8. Explain ASP.NET Core architecture.
9. What are the features of ASP.NET Core MVC?

### Additional important questions

10. Explain MVC architecture with a suitable diagram.
11. Explain the responsibilities of Model, View and Controller.
12. Explain the ASP.NET Core project structure.
13. Differentiate between `ConfigureServices()` and `Configure()`\.
14. Explain the responsibilities of `Program.cs` and `Startup.cs`\.
15. Compare the older and modern ASP.NET Core hosting models.
16. What is the purpose of `wwwroot`, `.csproj` and `launchSettings.json`?
17. Explain the role of Kestrel and reverse proxy.

### Quick memory sheet

| Term | One-line meaning |
|--------|--------|
| HTTP | Protocol for client-server communication |
| Request | Message sent by client |
| Response | Message returned by server |
| Kestrel | Built-in ASP.NET Core web server |
| Reverse Proxy | Forwards incoming requests to application servers |
| MVC | Model-View-Controller design pattern |
| Routing | Maps URLs to endpoints |
| Model Binding | Converts request data into C\# objects |
| Model Validation | Checks whether data satisfies validation rules |
| Middleware | Component in the HTTP request pipeline |
| DI | Supplies dependencies to classes |
| Razor | Syntax for generating dynamic HTML |
| Tag Helper | Server-side functionality for HTML elements |
| `Startup.cs` | Older hosting model configuration |
| `Program.cs` | Application entry point and modern configuration |

## 8\. Progress report

## Study progress

**Unit 1 - Language Preliminaries** (Completed)

**Unit 2 - Introduction to ASP.NET** (Completed)

**Unit 3 - HTTP and ASP.NET Core** (Completed)

**Units 4-9** (Remaining)

3 of 9 units covered. This tracks lesson coverage, not mastery or revision.

**Next: Unit 4 - Creating ASP.NET Core MVC Applications (10 hours).**

This is the largest unit in your syllabus and deserves substantial attention. We'll cover environment setup, controllers, actions, action results, Razor syntax, Tag Helpers, models, binding, validation, routing, Web APIs, JSON, Dependency Injection and IoC containers.

We'll follow your required order: textbook implementation first, modern .NET implementation second, and a comparison between them.

## Response:
11/29/2026, 8:42:07 AM · gpt-6

> **Locating Unit 4 source files**
>
>
> ****
>
> 
>
> **Located Unit 4 files, inspected ZIP contents, and analyzed scanned pages**
>
> 
>
> Worked for 3m 11s

# Unit 4 - Creating ASP.NET Core MVC Applications

(Starting Unit 4) 10 syllabus hours · One of the most important practical units

This unit teaches you how to build an actual web application using ASP.NET Core MVC. We'll follow your reference book's order and explain the older textbook approach first, then show how to do the same thing using your modern .NET SDK on Arch Linux.

The chapter outline in your reference book has four main areas\:

1. Setting up the environment.
2. Controllers and Actions - creating controllers, actions and action result types.
3. Rendering HTML with Views - Razor syntax and Tag Helpers.
4. Models, model binding and validation, URL routing, Web API controllers, JSON, Dependency Injection and IoC containers.

Let's begin with the foundation: how an MVC application is created and how its main parts work together.

## 1\. Setting up the environment

### 1.1 What do we need?

To develop an ASP.NET Core MVC application, we need\:

| Component | Purpose |
|--------|--------|
| \.NET SDK | Creates, builds and runs .NET applications |
| ASP.NET Core MVC | Framework for building web applications using MVC |
| Code editor | VS Code, for writing and editing code |
| Browser | Tests the web application |
| Terminal | Runs .NET CLI commands |

You already have the .NET SDK and VS Code on Arch Linux, so we can use the terminal instead of Visual Studio.

### 1.2 Create an MVC project

Run\:

```bash
dotnet --version
```

This checks your installed SDK version.

Create a new MVC project\:

```bash
dotnet new mvc -n Unit4MvcDemo
```

Move into the project\:

```bash
cd Unit4MvcDemo
```

Open it in VS Code\:

```bash
code .
```

Run the application\:

```bash
dotnet run
```

The terminal will show a local address, commonly something like\:

```text
https://localhost:7000
http://localhost:5000
```

Open the address shown in your own terminal in your browser. The exact port may be different.

[![Get started with ASP.NET Core MVC | Microsoft Learn](https://images.openai.com/static-rsc-4/JwgSvlp8P2JFwh_Pmt3eKCyXonmhF7_2KVlpGktrup8xMl6oamvYOHe6HnuYD6nMeDSsTnz5kqHS_N1RVFIm7FGz9M31bWGWv8mZ-kYALRiVB8mejy89L5gUX0uf4ljxaZur9htp91YjQPsgFJ_4tfT7YDhAbfzTwO4JlfteI8_MuIqFG7gzCTf-4ql9Qsjl?purpose=fullsize)](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/start-mvc?view=aspnetcore-10.0)

**Important\:** `dotnet new mvc` creates a ready-to-run MVC project. You do not need to manually create every folder and file.

### 1.3 Understanding the `wwwroot` folder

Your reference book explains that `wwwroot` is the **web root folder**\.

It stores static files that the browser can request directly, such as\:

- CSS files
- JavaScript files
- Images
- Other static assets

Example project structure\:

```text
Unit4MvcDemo/
├── Controllers/
├── Models/
├── Views/
├── wwwroot/
│   ├── css/
│   ├── js/
│   └── lib/
├── Program.cs
└── Unit4MvcDemo.csproj
```

For example, a CSS file stored at\:

```text
wwwroot/css/site.css
```

can normally be accessed through a URL like\:

```text
https://localhost:7000/css/site.css
```

ASP.NET Core serves these files when static-file middleware is enabled.

In a modern `Program.cs`, this is done with\:

```csharp
app.UseStaticFiles();
```

### 1.4 Textbook approach: `Startup.cs`

Your reference book describes the older ASP.NET Core hosting model, which uses two important methods\:

- `ConfigureServices()` - registers services in the Dependency Injection container.
- `Configure()` - configures the HTTP request-processing pipeline.

A simplified textbook-style `Startup.cs`\:

```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddControllersWithViews();
    }

    public void Configure(
        IApplicationBuilder app,
        IWebHostEnvironment env)
    {
        if (env.IsDevelopment())
        {
            app.UseDeveloperExceptionPage();
        }

        app.UseStaticFiles();

        app.UseRouting();

        app.UseEndpoints(endpoints =>
        {
            endpoints.MapControllerRoute(
                name: "default",
                pattern: "{controller=Home}/{action=Index}/{id?}");
        });
    }
}
```

The older `Program.cs` uses `IWebHostBuilder`\:

```csharp
public class Program
{
    public static void Main(string[] args)
    {
        WebHost.CreateDefaultBuilder(args)
            .UseStartup<Startup>()
            .Build()
            .Run();
    }
}
```

**Modern .NET equivalent\:** Your current project generally puts these responsibilities together in `Program.cs`\. We covered that modern structure in Unit 3. The important concepts remain the same: register services, configure middleware, map routes, and run the application.

---

## 2\. Controllers and Actions

This is where we start building the actual MVC application.

### 2.1 What is a Controller?

According to your reference book, a Controller acts as a **middleman between the Model and the View**\. It receives a request, processes it, and returns a result to the user.

A Controller is a C\# class.

For example\:

```text
Controllers/
    HomeController.cs
    ProductController.cs
    StudentController.cs
```

A controller generally inherits from the `Controller` base class.

```csharp
using Microsoft.AspNetCore.Mvc;

public class HomeController : Controller
{
}
```

Why inherit from `Controller`?

Because it provides useful MVC functionality, including helper methods such as\:

- `View()`
- `Content()`
- `Redirect()`
- `Json()`
- `NotFound()`
- `PartialView()`

### 2.2 Responsibilities of a Controller

Your reference book identifies three major responsibilities\:

1 **Handle the Request**

The controller receives and handles a request from the user.

---

2 **Build the Model**

It executes application logic and prepares the required data.

---

3 **Send the Response**

It returns a result, such as HTML, a file, JSON, or a redirect.

For example, imagine a student-management website\:

1. A user requests `/Student/Details/5`\.
2. `StudentController` receives the request.
3. It finds the student whose ID is `5`\.
4. It sends the student data to a View.
5. The View generates HTML and the browser displays it.

### 2.3 Controller naming conventions

The reference book explains three ways a class can be recognized as a controller\:

1. Its class name ends with `Controller`\.
2. It inherits from a class whose name ends with `Controller`\.
3. It is decorated with the `[Controller]` attribute.

The usual convention is to end the class name with `Controller`\.

Example\:

```csharp
public class ProductController : Controller
{
}
```

The file is usually placed inside the `Controllers` folder.

### 2.4 What is an Action?

An **Action** is a public method inside a Controller that handles a particular request.

Example\:

```csharp
using Microsoft.AspNetCore.Mvc;

public class HomeController : Controller
{
    public IActionResult Index()
    {
        return Content("Welcome to my website!");
    }

    public IActionResult About()
    {
        return Content("This is the About page.");
    }
}
```

Here\:

- `HomeController` is the controller.
- `Index()` is an action.
- `About()` is another action.
- `IActionResult` represents the result returned by an action.

By default, conventional routing can map URLs like these\:

| URL | Controller | Action |
|--------|--------|--------|
| `/Home/Index` | HomeController | Index |
| `/Home/About` | HomeController | About |
| `/Product/Details` | ProductController | Details |

Remember the general URL pattern\:

```text
/controller/action/optional-parameter
```

For example\:

```text
/Product/Details/5
```

This can call the `Details` action of `ProductController`, passing `5` as its parameter.

### 2.5 Practical: Create your first Controller

Inside your `Unit4MvcDemo` project, create\:

```text
Controllers/StudentController.cs
```

Add this code\:

```csharp
using Microsoft.AspNetCore.Mvc;

namespace Unit4MvcDemo.Controllers
{
    public class StudentController : Controller
    {
        public IActionResult Index()
        {
            return Content("Welcome to Student Management!");
        }

        public IActionResult About()
        {
            return Content("This is the Student About page.");
        }

        public IActionResult Details(int id)
        {
            return Content($"Student ID: {id}");
        }
    }
}
```

Run\:

```bash
dotnet run
```

Try these URLs in your browser, using the port displayed by your terminal\:

```text
https://localhost:YOUR_PORT/Student/Index
https://localhost:YOUR_PORT/Student/About
https://localhost:YOUR_PORT/Student/Details/5
```

Expected results\:

**`/Student/Index`**

Welcome to Student Management\!

**`/Student/About`**

This is the Student About page.

**`/Student/Details/5`**

Student ID: 5

Notice that we returned plain text using `Content()`\. Later, we'll return complete HTML pages using Views.

## 3\. Action Result Types

An Action does not always return plain text. It can return different types of responses depending on what the application needs.

Your reference book explains that MVC action methods commonly return `IActionResult`\.

### 3.1 What is `IActionResult`?

`IActionResult` is an interface that represents the result of an action method.

For example\:

```csharp
public IActionResult Index()
{
    return Content("Hello World!");
}
```

Here\:

- `IActionResult` is the return type.
- `Content()` creates a plain-text response.
- `"Hello World!"` is the response content.

### 3.2 Important Action Result Types

The reference book identifies these important result methods\:

| Method | Purpose |
|--------|--------|
| `View()` | Returns an HTML View |
| `PartialView()` | Returns a partial View |
| `Content()` | Returns plain text |
| `Json()` | Returns JSON data |
| `File()` | Returns a file |
| `Redirect()` | Redirects to another URL |
| `RedirectPermanent()` | Permanently redirects to another URL |
| `StatusCode()` | Returns a specified HTTP status code |
| `NotFound()` | Returns HTTP 404 |

Let's understand them with code.

**1\. View() - Return an HTML page**

```csharp
public IActionResult Index()
{
    return View();
}
```

This searches for a matching View, commonly\:

```text
Views/Home/Index.cshtml
```

**2\. Content() - Return plain text**

```csharp
public IActionResult Message()
{
    return Content("Hello from ASP.NET Core!");
}
```

**3\. Json() - Return JSON data**

```csharp
public IActionResult GetStudent()
{
    var student = new
    {
        Id = 1,
        Name = "Ram",
        Age = 22
    };

    return Json(student);
}
```

Example response\:

```json
{
    "id": 1,
    "name": "Ram",
    "age": 22
}
```

**4\. Redirect() - Redirect to another URL**

```csharp
public IActionResult GoHome()
{
    return Redirect("/Home/Index");
}
```

**5\. NotFound() - Return a 404 response**

```csharp
public IActionResult Details(int id)
{
    if (id <= 0)
    {
        return NotFound();
    }

    return Content($"Student ID: {id}");
}
```

If the ID is invalid, the server returns HTTP 404 (Not Found).

**6\. File() - Return a file**

```csharp
public IActionResult Download()
{
    var data = System.IO.File.ReadAllBytes("wwwroot/sample.pdf");

    return File(data, "application/pdf", "sample.pdf");
}
```

This returns a PDF file as a downloadable response.

### 3.3 `IActionResult` vs `ActionResult`

Both are used as return types for MVC action methods.

- `IActionResult` is an interface.
- `ActionResult` is a base class that implements `IActionResult`\.
- `ViewResult`, `ContentResult`, `JsonResult`, and `NotFoundResult` are examples of concrete result types.

For most MVC controller actions, using `IActionResult` is a convenient choice.

For Web APIs, you will also encounter `ActionResult<T>`, which allows an action to return a specific data type or an HTTP result.

### 3.4 One action can return different results

This is especially important for exams.

```csharp
public IActionResult Details(int id)
{
    if (id == 1)
    {
        return Content("Student found!");
    }

    return NotFound();
}
```

The same action can return\:

- A successful response if the student exists.
- A 404 response if the student does not exist.

---

## 4\. Handling GET and POST requests

Your reference book demonstrates that multiple actions can have the same name when they handle different HTTP request methods.

This is very important for form submission.

Consider a student registration page.

- GET: Display the registration form.
- POST: Receive the submitted form data.

### Textbook-style implementation

```csharp
[HttpGet]
public IActionResult Register()
{
    return View();
}

[HttpPost]
public IActionResult Register(Student student)
{
    return Content("Student registered!");
}
```

Both methods are named `Register`, but their HTTP methods are different.

| Attribute | Purpose |
|--------|--------|
| `[HttpGet]` | Handles GET requests |
| `[HttpPost]` | Handles POST requests |
| `[HttpPut]` | Handles PUT requests |
| `[HttpDelete]` | Handles DELETE requests |

### How does it work?

**User opens registration page**

GET /Student/Register

**GET Register()**

Returns registration form (View)

**User fills and submits form**

POST /Student/Register

**POST Register(Student student)**

Receives submitted data and processes it

**Modern .NET\:** These controller attributes and action-result methods still work in modern ASP.NET Core MVC. You do not need to rewrite them just because `Startup.cs` has been replaced by the modern hosting model.

---

## Exam preparation - Check your understanding

Try these questions. You don't need to answer all of them before we continue.

**Quick practice** (4 questions)

[Check answers] [Reset]

**Next lesson\:** Rendering HTML with Views - how Controllers send data to `.cshtml` files, how Razor syntax works, and how Partial Views and Layouts reduce code duplication. This is also where we'll cover capturing Razor output, an important question from your 2082 paper.

## Response:
11/29/2026, 9:20:02 AM · gpt-6

> ****
>
> 
>
> **Listing Unit 4 Pages for Inspection**
>
>
> **Inspected Unit 4 PDF pages through extraction and visual analysis**
>
> 
>
> Worked for 3m 6s

# Unit 4 - Lesson 2: Rendering HTML with Views

In the previous lesson, we created a `StudentController` and returned plain text using `Content()`\.

But real websites need complete HTML pages: headings, tables, forms, navigation bars, images and other content.

ASP.NET Core MVC uses **Views** to generate those HTML pages.

## 1\. What is a View?

A **View** is a component of MVC responsible for presenting data to the user. It contains HTML markup and can also contain Razor syntax to display dynamic data.

For example, suppose a student visits\:

```text
/Student/Index
```

The controller processes the request and returns a View. The View generates HTML, which is sent to the browser.

**Browser**

Requests /Student/Index

**StudentController**

Index() action executes

**Index.cshtml (View)**

Generates HTML using markup and Razor

**Browser displays the HTML page**

### Important characteristics

- Views are generally stored in the `Views` folder.
- A View file uses the `.cshtml` extension.
- `.cshtml` means a file containing HTML and C\# Razor syntax.
- Views are responsible for presentation, not the main business logic.
- Views help separate the user interface from application logic.

## 2\. View folder structure and conventions

Your reference book explains two important locations for Views\:

```text
Views/
├── Home/
│   ├── Index.cshtml
│   ├── About.cshtml
│   └── Contact.cshtml
│
├── Student/
│   ├── Index.cshtml
│   └── Details.cshtml
│
└── Shared/
    ├── _Layout.cshtml
    └── _ValidationScriptsPartial.cshtml
```

**Controller-specific Views**

A View for `HomeController` is normally placed in\:

```text
Views/Home/
```

A View for `StudentController` is normally placed in\:

```text
Views/Student/
```

**Shared Views**

Views that can be reused by different controllers are placed in\:

```text
Views/Shared/
```

For example, `_Layout.cshtml` is commonly stored there.

### How does ASP.NET Core find a View?

Suppose we have\:

```csharp
public IActionResult About()
{
    return View();
}
```

ASP.NET Core performs View discovery. It normally searches for\:

```text
Views/Student/About.cshtml
```

if the action belongs to `StudentController`\.

You can also specify a View explicitly\:

```csharp
return View("Contact");
```

Or provide a model\:

```csharp
return View(student);
```

Or specify both the View name and model\:

```csharp
return View("Details", student);
```

**Exam point\:** View discovery is the process ASP.NET Core uses to determine which View file should be rendered based on the action's returned View name.

## 3\. Create your first View

Let's use the project from the previous lesson.

Create this file\:

```text
Views/Student/Index.cshtml
```

Add\:

```html
<h1>Student Management System</h1>

<p>Welcome to our website.</p>

<h2>Student Information</h2>
<p>This page displays student information.</p>
```

Now update the `Index()` action in `StudentController.cs`\:

```csharp
public IActionResult Index()
{
    return View();
}
```

Run the application and visit\:

```text
/Student/Index
```

Instead of plain text, the browser now displays an HTML page.

Notice the difference\:

```csharp
return Content("Hello");
```

returns plain text, while\:

```csharp
return View();
```

asks MVC to render a View.

## 4\. Passing data from Controller to View

A Controller often retrieves information and needs to send it to a View.

For example, suppose we want to display\:

- Student name
- Student age
- Student address

Your reference book explains three main approaches\:

1. Strongly typed data using a ViewModel.
2. Weakly typed data using `ViewData`\.
3. Weakly typed data using `ViewBag`\.

Let's understand each.

### 4.1 Strongly typed data - ViewModel

A ViewModel is a C\# class that defines the data a particular View needs.

For example, create\:

```text
Models/Student.cs
```

```csharp
namespace Unit4MvcDemo.Models
{
    public class Student
    {
        public int Id { get; set; }

        public string Name { get; set; } = "";

        public int Age { get; set; }

        public string Address { get; set; } = "";
    }
}
```

This class defines the structure of a Student object.

Now pass the object from the Controller\:

```csharp
using Microsoft.AspNetCore.Mvc;
using Unit4MvcDemo.Models;

public class StudentController : Controller
{
    public IActionResult Details()
    {
        var student = new Student
        {
            Id = 1,
            Name = "Ram",
            Age = 22,
            Address = "Kathmandu"
        };

        return View(student);
    }
}
```

Notice\:

```csharp
return View(student);
```

This sends the Student object to the View.

Now create\:

```text
Views/Student/Details.cshtml
```

Add\:

```cshtml
@model Unit4MvcDemo.Models.Student

<h1>Student Details</h1>

<p>ID: @Model.Id</p>
<p>Name: @Model.Name</p>
<p>Age: @Model.Age</p>
<p>Address: @Model.Address</p>
```

Let's understand the important Razor directives\:

- `@model` declares the type of data the View expects.
- `@Model` accesses the actual object passed by the Controller.
- `@Model.Name` accesses the Name property.
- `@Model.Age` accesses the Age property.

**What happens when `/Student/Details` is requested?**

1. Controller creates a Student object.
2. `return View(student)` sends it to the View.
3. `@model` declares that the View expects a Student.
4. `@Model.Name` and other expressions access its properties.
5. Razor generates HTML for the browser.

**Why is it called strongly typed?**

Because the View knows the exact data type it receives.

For example\:

```cshtml
@Model.Name
```

The compiler and editor can help identify incorrect property names and incompatible types.

This makes strongly typed Views more reliable than loosely typed approaches.

### 4.2 Weakly typed data - ViewData

`ViewData` is a dictionary-like object used to pass data between a Controller and a View.

It stores values using string keys.

**Controller\:**

```csharp
public IActionResult About()
{
    ViewData["Title"] = "About Us";
    ViewData["Message"] = "Welcome to our website";

    return View();
}
```

**View - `Views/Student/About.cshtml`\:**

```cshtml
<h1>@ViewData["Title"]</h1>

<p>@ViewData["Message"]</p>
```

Output\:

# About Us

Welcome to our website

Important point: `ViewData` uses string keys, and values are stored as objects. If you retrieve a non-string value, you may need to cast it to the expected type.

Example\:

```csharp
ViewData["Age"] = 22;
```

Retrieve it\:

```cshtml
@{
    int age = (int)ViewData["Age"]!;
}

<p>Age: @age</p>
```

### 4.3 Weakly typed data - ViewBag

`ViewBag` is another way to pass data from a Controller to a View.

It provides dynamic property access to the same underlying data collection used by `ViewData`\.

**Controller\:**

```csharp
public IActionResult About()
{
    ViewBag.Title = "About Us";
    ViewBag.Message = "Welcome to our website";

    return View();
}
```

**View\:**

```cshtml
<h1>@ViewBag.Title</h1>

<p>@ViewBag.Message</p>
```

Notice the difference\:

```csharp
ViewData["Title"] = "About Us";
```

Compared with\:

```csharp
ViewBag.Title = "About Us";
```

Both can pass the same information.

### 4.4 ViewData vs ViewBag vs ViewModel

| Feature | ViewData | ViewBag | ViewModel |
|--------|--------|--------|--------|
| Type | Dictionary | Dynamic wrapper | Strongly typed class |
| Access | String key | Property | Object property |
| Compile-time checking | No | No | Yes |
| Type casting | Sometimes needed | Not usually | Not usually |
| Best use | Small amounts of data | Small amounts of data | Structured View data |

**Important textbook point\:** ViewData and ViewBag refer to the same underlying collection. They are not two separate storage systems.

**My recommendation for real applications\:** Prefer a strongly typed ViewModel when passing structured data to a View. It gives better type safety and makes the code easier to maintain.

---

## 5\. Layout Views

Imagine your website has 20 pages.

Every page needs the same\:

- Header
- Navigation menu
- Footer
- Common CSS and JavaScript files

Would you write the same HTML on all 20 pages?

That would create unnecessary code duplication.

ASP.NET Core MVC solves this problem through **Layout Views**\.

A Layout View defines the common structure shared by multiple pages.

### 5.1 Example of a Layout View

A common Layout file is\:

```text
Views/Shared/_Layout.cshtml
```

Example\:

```cshtml
<!DOCTYPE html>
<html>
<head>
    <title>Student Management</title>
</head>

<body>

    <header>
        <h1>Student Management System</h1>
    </header>

    <nav>
        <a href="/">Home</a>
        <a href="/Student/Index">Students</a>
        <a href="/Home/About">About</a>
    </nav>

    <main>
        @RenderBody()
    </main>

    <footer>
        <p>Copyright 2026</p>
    </footer>

</body>
</html>
```

The most important line is\:

```cshtml
@RenderBody()
```

It specifies where the content of the individual View will be inserted.

For example, if the user opens `Student/Index`, its content appears inside `@RenderBody()`\.

**How a Layout works**

**Header**

**Navigation menu**

(\@RenderBody())

**Individual View content**

Student/Index.cshtml or Home/About.cshtml

**Footer**

All pages can reuse the same Layout while displaying different content in its body area.

### 5.2 How does a View use the Layout?

The default MVC project usually configures a shared layout through\:

```text
Views/_ViewStart.cshtml
```

Its content commonly looks like this\:

```cshtml
@{
    Layout = "_Layout";
}
```

This tells MVC to use the shared `_Layout.cshtml` for Views in that directory hierarchy, unless a View overrides it.

A View can also specify a layout directly\:

```cshtml
@{
    Layout = "/Views/Shared/_Layout.cshtml";
}
```

### 5.3 What is `@RenderSection()`?

Sometimes we need a page-specific section, such as additional JavaScript or CSS.

A Layout can define a section\:

```cshtml
<head>
    <title>My Website</title>
    @await RenderSectionAsync("Scripts", required: false)
</head>
```

An individual View can provide its content\:

```cshtml
@section Scripts {
    <script>
        console.log("Student page loaded");
    </script>
}
```

`required: false` means the individual View does not have to define that section.

**Exam distinction\:**

- `@RenderBody()` renders the main content of the View.
- `@RenderSection()` renders an optional or required named section.

## 6\. Partial Views

Suppose your website has a student profile section that appears on several pages.

Instead of writing the same HTML repeatedly, you can create a reusable piece of View called a **Partial View**\.

A Partial View is a reusable `.cshtml` file that renders a portion of an HTML page.

### 6.1 Create a Partial View

Create\:

```text
Views/Shared/_Greeting.cshtml
```

Add\:

```cshtml
<div>
    <h3>Hello, welcome!</h3>
    <p>Welcome to Student Management System.</p>
</div>
```

The underscore at the beginning of `_Greeting.cshtml` is a common naming convention for Partial Views.

### 6.2 Render a Partial View

Inside another View, use\:

```cshtml
<h1>Student Dashboard</h1>

@await Html.PartialAsync("_Greeting")
```

The Partial View's HTML is inserted where the method is called.

The reference book also shows passing data into a Partial View\:

```cshtml
@await Html.PartialAsync(
    "_Greeting",
    Model
)
```

You can pass a strongly typed model, or use a `ViewDataDictionary` to pass additional data.

### 6.3 Layout vs Partial View

| Layout View | Partial View |
|--------|--------|
| Defines the overall page structure | Defines a reusable part of a page |
| Commonly contains header, navigation and footer | Commonly contains reusable widgets or sections |
| Uses `@RenderBody()` | Can be rendered using `Html.PartialAsync()` |
| Used as a shared page template | Used wherever a reusable section is needed |

**Remember\:** A Layout defines the overall structure; a Partial View provides a reusable fragment.

---

## 7\. Razor Syntax

This is an important topic from your reference book and examination syllabus.

### 7.1 What is Razor?

Razor is a server-side markup syntax used in ASP.NET Core to combine HTML with C\# code.

It allows developers to generate dynamic HTML pages.

For example, suppose we have\:

```csharp
string name = "Sachin";
```

We want to display the name inside HTML.

Using Razor\:

```cshtml
<p>Hello, @name</p>
```

Output\:

```html
<p>Hello, Sachin</p>
```

The main symbol in Razor is\:

(\@)

The `@` symbol tells Razor that C\# code or an expression follows.

### 7.2 Basic Razor syntax

**A. Display a variable**

```cshtml
@{
    string name = "Ram";
}

<h1>Hello, @name</h1>
```

Output\:

```text
Hello, Ram
```

**B. Display a method or property**

```cshtml
<p>Current date: @DateTime.Now</p>
```

**C. Display an expression**

```cshtml
<p>Sum: @(10 + 20)</p>
```

Output\:

```text
Sum: 30
```

Parentheses make an explicit Razor expression.

**D. Razor code block**

Use `@{ }` to write multiple C\# statements.

```cshtml
@{
    int a = 10;
    int b = 20;
    int sum = a + b;
}

<p>Result: @sum</p>
```

**E. Conditional statement**

```cshtml
@{
    int age = 20;
}

@if (age >= 18)
{
    <p>You are eligible.</p>
}
else
{
    <p>You are not eligible.</p>
}
```

**F. Loop**

```cshtml
@{
    string[] students = { "Ram", "Hari", "Sita" };
}

<ul>
@foreach (var student in students)
{
    <li>@student</li>
}
</ul>
```

Output\:

- Ram
- Hari
- Sita

### 7.3 Razor comments

Razor supports server-side comments\:

```cshtml
@*
    This is a Razor comment.
    It will not be sent to the browser.
*@
```

This is different from an HTML comment\:

```html
<!-- This HTML comment is visible in the page source -->
```

### 7.4 HTML Encoding and `Html.Raw()`

This is particularly important because it relates to web application security.

By default, Razor automatically HTML-encodes normal expressions.

For example\:

```cshtml
@{
    string message = "<b>Hello</b>";
}

<p>@message</p>
```

The browser displays the text\:

```text
<b>Hello</b>
```

It does not interpret it as bold HTML.

Why? Because Razor encodes the HTML characters to help prevent Cross-Site Scripting (XSS).

The reference book also introduces `Html.Raw()`\.

```cshtml
<p>@Html.Raw(message)</p>
```

Now the browser interprets the HTML and displays\:

**Hello**

(Security warning)

Never use `Html.Raw()` with untrusted user input. It bypasses normal HTML encoding and can introduce XSS vulnerabilities.

### 7.5 Important Razor syntax summary

| Syntax | Purpose |
|--------|--------|
| `@variable` | Display a variable |
| `@DateTime.Now` | Display a C\# property or expression |
| `@(expression)` | Explicit expression |
| `@{ }` | C\# code block |
| `@if` | Conditional statement |
| `@foreach` | Loop through data |
| `@model` | Declare View model type |
| `@Model` | Access the View model |
| `@* *@` | Razor comment |
| `@Html.Raw()` | Render HTML without automatic encoding |

---

## 8\. Benefits of Views

Your reference book identifies these major benefits\:

1. **Separation of Concerns\:** Separates user-interface markup from business logic.
2. **Maintainability\:** Organizes the application into separate files.
3. **Loose Coupling\:** Views can be changed independently of business logic.
4. **Reusability\:** Layouts and Partial Views reduce duplicated HTML.
5. **Testability\:** Separating application components makes them easier to test.

## Exam-focused questions

These are the questions I'd prioritize from this lesson.

**Short-answer questions (2-5 marks)**

1. What is a View in ASP.NET Core MVC?
2. What is Razor syntax?
3. Differentiate between ViewData and ViewBag.
4. What is a strongly typed View?
5. What is a Layout View?
6. What is a Partial View?
7. Differentiate between `@RenderBody()` and `@RenderSection()`\.
8. What is HTML encoding in Razor?

**Long-answer / programming questions (5-10 marks)**

1. Explain how data is passed from a Controller to a View using ViewModel, ViewData and ViewBag, with examples.
2. Explain Razor syntax with suitable examples of variables, expressions, conditions and loops.
3. Explain Layout Views and Partial Views. How do they reduce code duplication?
4. Write an ASP.NET Core MVC program that displays student details using a strongly typed View.
5. Explain how Razor protects an application through automatic HTML encoding.

### Quick revision check

**Test yourself**

[Check answers]

**Progress\:** We've covered Views, ViewModels, ViewData, ViewBag, Layouts, Partial Views and Razor syntax. Next we'll study Tag Helpers, followed by Model Binding and Model Validation - essential parts of Unit 4.

## Response:
11/29/2026, 11:56:22 AM · gpt-6

> **Listing Reference Source Files**
>
>
> ****
>
> 
>
> **Inspected Unit 4 reference files and reviewed PDF pages 27–40**
>
> 
>
> Worked for 2m 11s

# Unit 4 - Lesson 3: Tag Helpers

Your reference book introduces **Tag Helpers** immediately after Razor syntax (printed pages 190-199).

This is an important topic because Tag Helpers make it easier to generate HTML elements using ASP.NET Core MVC features.

## 1\. What are Tag Helpers?

A **Tag Helper** is a feature of ASP.NET Core that allows server-side C\# code to participate in creating and rendering HTML elements in Razor Views.

In simple words\:

Tag Helpers allow us to write HTML-like code with special ASP.NET Core attributes that help generate the correct HTML.

For example, instead of manually writing a link\:

```html
<a href="/Student/Details/5">View Details</a>
```

We can write\:

```cshtml
<a asp-controller="Student"
   asp-action="Details"
   asp-route-id="5">
    View Details
</a>
```

ASP.NET Core processes the Tag Helper attributes and generates the appropriate HTML link.

### Main characteristics

According to the reference book\:

1. Tag Helpers enable server-side code to participate in creating and rendering HTML elements.
2. They are similar to HTML Helpers, but look more like ordinary HTML.
3. They are written in C\# and target HTML elements based on element names and attributes.
4. They reduce explicit transitions between HTML and C\# in Razor Views.
5. They can generate additional HTML or modify existing HTML.

## 2\. HTML Helpers vs Tag Helpers

Before Tag Helpers, ASP.NET MVC developers commonly used HTML Helpers.

For example, an HTML Helper\:

```cshtml
@Html.ActionLink(
    "Details",
    "Details",
    new { id = 5 }
)
```

The equivalent Tag Helper\:

```cshtml
<a asp-action="Details"
   asp-route-id="5">
    Details
</a>
```

| HTML Helpers | Tag Helpers |
|--------|--------|
| Written using C\# method calls | Written using HTML-like elements |
| Uses `@Html` syntax | Uses `asp-*` attributes |
| Can be less readable in complex markup | Often easier to read alongside HTML |
| Generates HTML | Generates HTML |

Both approaches are still useful in ASP.NET Core MVC.

---

## 3\. Making Tag Helpers available

Your reference book explains that Tag Helpers must be made available to Razor Views before they can be used.

The standard file is\:

```text
Views/_ViewImports.cshtml
```

Add\:

```cshtml
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

Let's understand this\:

- `@addTagHelper` makes Tag Helpers available.
- `*` means all Tag Helpers from the specified assembly.
- `Microsoft.AspNetCore.Mvc.TagHelpers` is the assembly containing built-in MVC Tag Helpers.

This makes the built-in Tag Helpers available to Views in the `Views` directory and its subdirectories.

### Other directives from the textbook

| Directive | Purpose |
|--------|--------|
| `@addTagHelper` | Makes Tag Helpers available |
| `@removeTagHelper` | Removes previously added Tag Helpers |
| `@tagHelperPrefix` | Specifies a prefix required to use Tag Helpers |

For example\:

```cshtml
@tagHelperPrefix th:
```

With this prefix, Tag Helpers must use `th:`\:

```cshtml
<th:label asp-for="Name"></th:label>
```

Instead of\:

```cshtml
<label asp-for="Name"></label>
```

### Opting out of a Tag Helper

The reference book explains that the `!` opt-out character disables a Tag Helper for an individual HTML element.

Example\:

```cshtml
<!span asp-validation-for="Email"
      class="text-danger"></!span>
```

This tells Razor not to process that element using the Tag Helper.

---

## 4\. Important Built-in Tag Helpers

Your reference book covers several built-in Tag Helpers. Let's focus on the ones most useful for practical MVC development.

### 4.1 Anchor Tag Helper

The Anchor Tag Helper generates links to MVC controller actions.

Example\:

```cshtml
<a asp-controller="Student"
   asp-action="Details"
   asp-route-id="5">
    View Student
</a>
```

Explanation\:

| Attribute | Meaning |
|--------|--------|
| `asp-controller` | Specifies the controller |
| `asp-action` | Specifies the action method |
| `asp-route-id` | Supplies the route parameter |

Suppose the application uses conventional routing\:

```text
{controller}/{action}/{id?}
```

The generated link will commonly be\:

```html
<a href="/Student/Details/5">View Student</a>
```

**Why use it?**

If your application's route configuration changes, the Anchor Tag Helper can generate the URL according to the configured routing system rather than requiring you to manually construct it.

### 4.2 Form Tag Helper

The Form Tag Helper is applied to the HTML `form` element.

Example\:

```cshtml
<form asp-controller="Student"
      asp-action="Create"
      method="post">

    <input type="text" name="Name" />

    <button type="submit">Save</button>

</form>
```

This generates a form whose action points to the `Create` action of `StudentController`\.

The reference book also explains that the Form Tag Helper automatically inserts an anti-forgery token for applicable POST forms.

This helps protect against Cross-Site Request Forgery (CSRF).

### 4.3 Label Tag Helper

The Label Tag Helper is applied to the HTML `label` element.

Example\:

```cshtml
<label asp-for="Name"></label>
```

If the model has a property called `Name`, this generates something similar to\:

```html
<label for="Name">Name</label>
```

The label text can also be influenced by Data Annotations such as `[Display]`\.

### 4.4 Input Tag Helper

The Input Tag Helper is applied to the HTML `input` element.

Example\:

```cshtml
<input asp-for="Name" />
```

If `Name` is a string property, it generates something similar to\:

```html
<input type="text"
       id="Name"
       name="Name"
       value="" />
```

The generated input's type, name, ID and other attributes depend on the model property and its metadata.

### 4.5 Validation Tag Helpers

These Tag Helpers display validation messages associated with model properties.

**Validation Message Tag Helper\:**

```cshtml
<span asp-validation-for="Name"
      class="text-danger"></span>
```

Displays the validation message for the `Name` property.

**Validation Summary Tag Helper\:**

```cshtml
<div asp-validation-summary="All"
     class="text-danger"></div>
```

Displays a summary of validation errors.

These are especially useful when we study Model Validation.

---

## 5\. Practical example - Student Registration Form

Let's combine the Tag Helpers into one working example.

### Step 1: Create the model

File\:

```text
Models/Student.cs
```

```csharp
using System.ComponentModel.DataAnnotations;

namespace Unit4MvcDemo.Models;

public class Student
{
    public int Id { get; set; }

    [Required]
    public string Name { get; set; } = "";

    [Required]
    [EmailAddress]
    public string Email { get; set; } = "";
}
```

Here\:

- `[Required]` means the field must contain a value.
- `[EmailAddress]` checks whether the supplied value has a valid email-address format.

We'll explain these attributes properly in the next lesson.

### Step 2: Create the Controller

File\:

```text
Controllers/StudentController.cs
```

```csharp
using Microsoft.AspNetCore.Mvc;
using Unit4MvcDemo.Models;

namespace Unit4MvcDemo.Controllers;

public class StudentController : Controller
{
    [HttpGet]
    public IActionResult Create()
    {
        return View();
    }

    [HttpPost]
    [ValidateAntiForgeryToken]
    public IActionResult Create(Student student)
    {
        if (!ModelState.IsValid)
        {
            return View(student);
        }

        return Content(
            $"Student {student.Name} registered successfully!"
        );
    }
}
```

We have two actions with the same name\:

- GET `Create()` displays the form.
- POST `Create(Student student)` receives the submitted data.

`ModelState.IsValid` checks whether model validation succeeded.

### Step 3: Create the View

Create\:

```text
Views/Student/Create.cshtml
```

Add\:

```cshtml
@model Unit4MvcDemo.Models.Student

<h1>Student Registration</h1>

<form asp-controller="Student"
      asp-action="Create"
      method="post">

    <div>
        <label asp-for="Name"></label>

        <input asp-for="Name" />

        <span asp-validation-for="Name"
              class="text-danger"></span>
    </div>

    <div>
        <label asp-for="Email"></label>

        <input asp-for="Email" />

        <span asp-validation-for="Email"
              class="text-danger"></span>
    </div>

    <button type="submit">Register</button>

</form>
```

### Step 4: Make sure Tag Helpers are enabled

Open\:

```text
Views/_ViewImports.cshtml
```

It should include\:

```cshtml
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

A project created with `dotnet new mvc` normally already has this configuration.

### Step 5: Run and test

```bash
dotnet run
```

Visit\:

```text
/Student/Create
```

[![Form Validation in ASP.NET Core - The Engineering Projects](https://images.openai.com/static-rsc-4/qO7_ywVYXXg-JfyIJkMOwDVdCtkk-sgCIA7p6HDt5M6Rd5ZkpUFaUlCqwghJuvd9bxKy2PKzrPQCqQzKz79WM8iWI8lPz2ck7fy2OE3ptoUt6fLEvMXtKPM8cRh-Qo5baAvxkoc0IX_QgwWOLOUyGrFYwzKGFO1iFYLCkWRK8hLyfKXxfgGt5sfpYnB1izPh?purpose=fullsize)](https://www.theengineeringprojects.com/2020/01/form-validation-in-asp-net-core.html)

Try submitting an empty form. The required-field validation should identify missing values when validation scripts are configured.

**Note\:** The form's server-side validation works through model validation even if JavaScript validation scripts are unavailable. Client-side validation additionally requires the appropriate validation scripts, commonly included in the default MVC template.

---

## 6\. List of Built-in Tag Helpers - Reference Book

The textbook's printed page 199 provides a table of built-in Tag Helpers.

Here are the main entries from that table\:

| Tag Helper | Target element | Common attributes |
|--------|--------|--------|
| Form Tag Helper | `<form>` | `asp-action`, `asp-controller`, `asp-area` |
| Anchor Tag Helper | `<a>` | `asp-action`, `asp-controller`, `asp-route` |
| Cache Tag Helper | `<cache>` | `expires-after`, `expires-on`, `priority` |
| Environment Tag Helper | `<environment>` | `names`, `include`, `exclude` |
| Image Tag Helper | `<img>` | `asp-append-version` |
| Input Tag Helper | `<input>` | `asp-for` |
| Label Tag Helper | `<label>` | `asp-for` |
| Link Tag Helper | `<link>` | `href-include`, `href-exclude`, `fallback-href` |
| Options Tag Helper | `<select>` | `asp-for`, `asp-items` |

---

## 7\. Textbook approach vs Modern ASP.NET Core

The Tag Helper concepts from your book are still used in modern ASP.NET Core MVC.

| Textbook concept | Modern implementation |
|--------|--------|
| `@addTagHelper` | Still used |
| `asp-controller` | Still used |
| `asp-action` | Still used |
| `asp-route-id` | Still used |
| `asp-for` | Still used |
| `asp-validation-for` | Still used |
| `Views/_ViewImports.cshtml` | Still used |

The main difference is that modern projects use the newer hosting configuration in `Program.cs`; the Tag Helper syntax itself remains familiar.

---

## 8\. Exam preparation

**Important short questions**

1. Define Tag Helpers.
2. What is the purpose of `@addTagHelper`?
3. Differentiate between HTML Helpers and Tag Helpers.
4. What is the purpose of the Anchor Tag Helper?
5. Explain Form, Label and Input Tag Helpers.
6. What is the purpose of the `asp-for` attribute?
7. What is the purpose of the Validation Message Tag Helper?

**Important long/programming questions**

1. Explain Tag Helpers in ASP.NET Core MVC and describe their advantages.
2. Explain the Form, Anchor, Label and Input Tag Helpers with examples.
3. Create a student registration form using ASP.NET Core MVC Tag Helpers.
4. Explain how Tag Helpers are registered and made available to Razor Views.

### Test yourself

**Unit 4 - Tag Helpers Quiz**

[Check answers]

---

**Progress in Unit 4\:** We've completed the environment setup, Controllers and Actions, Action Result Types, Views, Razor syntax, Layouts, Partial Views and Tag Helpers.

**Next lesson: Models, Model Binding and Model Validation.** We'll learn how submitted HTML form data automatically becomes C\# objects, how ASP.NET Core validates it, and how to write a complete practical example. This is a foundational topic for building real MVC applications.

## Response:
11/29/2026, 12:32:41 PM · gpt-6

> **Inspecting Unit 4 Source Pages**
>
>
> ****
>
> 
>
> **Inspected Unit 4 source pages**
>
> 
>
> **Searched reference books and inspected ZIP contents for model binding topics**
>
> 
>
> **Listing Unit 4 Zip Contents**
>
>
> **Inspected Unit 4 PDF contents and rendered pages for analysis**
>
> 
>
> Worked for 3m 14s

# Unit 4 - Lesson 4: Models, Model Binding and Model Validation

This is one of the most important lessons in Unit 4. It explains how data travels from an HTML form into a C\# object, and how ASP.NET Core checks whether that data is valid.

Your reference book covers these topics around printed pages 202-207.

We'll study them in this order\:

1. What is a Model?
2. What is Model Binding?
3. How Model Binding works with route values, query strings and form values.
4. Model Binding with complex types.
5. Data Annotations.
6. Model Validation and `ModelState.IsValid`\.
7. A complete practical implementation using your modern .NET project.

## 1\. What is a Model?

A **Model** is a C\# class that represents the data used by an application.

For example, in a Student Management System, a student may have\:

- Student ID
- Name
- Email
- Branch
- Gender
- Address

We can represent this information using a C\# class.

```csharp
public class Student
{
    public int StudentId { get; set; }

    public string Name { get; set; } = "";

    public string Email { get; set; } = "";

    public string Branch { get; set; } = "";

    public string Gender { get; set; } = "";

    public string Address { get; set; } = "";
}
```

This class is a Model.

### Why do we need Models?

Imagine building a student registration application without a Model. You might have to manage every student's name, email, branch and address separately.

A Model groups related information into a single object.

For example\:

```csharp
Student student = new Student
{
    StudentId = 1,
    Name = "Ram",
    Email = "ram@example.com",
    Branch = "CSIT",
    Gender = "Male",
    Address = "Kathmandu"
};
```

Now all the student's information is available through one object.

**Remember\:** A Model represents application data and can also contain validation rules and related behavior. In a larger application, a ViewModel may be created specifically for the data a particular View needs.

---

## 2\. What is Model Binding?

(Important concept)

According to your reference book\:

**Model Binding extracts data from an HTTP request and provides that data to the parameters of a Controller action method.**

Let's understand this with a simple example.

Suppose a user visits\:

```text
http://localhost:52191/Home/Details/101
```

Your Controller has this action\:

```csharp
public IActionResult Details(int Id)
{
    return Content("Student ID: " + Id);
}
```

What happens?

1. The browser sends an HTTP request.
2. ASP.NET Core routing identifies `HomeController` and its `Details` action.
3. The route contains the value `101`\.
4. Model Binding maps `101` to the action's `Id` parameter.
5. The action executes.

The result is\:

```text
Student ID: 101
```

Notice something important: we did not manually extract the ID from the URL. ASP.NET Core did it automatically.

That is Model Binding.

### Model Binding execution flow

**HTTP Request**

/Home/Details/101

**Routing**

Finds HomeController → Details

**Model Binding**

Maps route value 101 to Id

**Action Method**

Details(int Id) executes

## 3\. Model Binding with different HTTP request data sources

Your reference book identifies three primary data sources for Model Binding, in this order\:

1. Form values.
2. Route values.
3. Query-string values.

Let's understand each separately.

### 3.1 Route values

Route values are values provided by the routing system.

Example URL\:

```text
/Home/Details/101
```

Default route pattern\:

```text
{controller=Home}/{action=Index}/{id?}
```

Controller\:

```csharp
public IActionResult Details(int id)
{
    return Content($"Student ID: {id}");
}
```

Here, the value `101` is mapped to `id`\.

The important point is that the route parameter and action parameter are matched by name.

### 3.2 Query-string values

A query string is additional information included in a URL after the `?` symbol.

Example\:

```text
/Home/Details/101?name=dotnet
```

Controller\:

```csharp
public IActionResult Details(int id, string name)
{
    return Content($"ID: {id}, Name: {name}");
}
```

Expected result\:

```text
ID: 101, Name: dotnet
```

Explanation\:

- `101` is obtained from the route.
- `dotnet` is obtained from the query string.
- Both values are automatically assigned to the action parameters.

Another example\:

```text
/Student/Search?name=Ram&branch=CSIT
```

Controller\:

```csharp
public IActionResult Search(string name, string branch)
{
    return Content($"Name: {name}, Branch: {branch}");
}
```

### 3.3 Form values

Form values are submitted through HTML forms, commonly using an HTTP POST request.

Suppose a form contains\:

```html
<form method="post">
    <input type="text" name="Name" />
    <input type="text" name="Email" />

    <button type="submit">Submit</button>
</form>
```

The Controller\:

```csharp
[HttpPost]
public IActionResult Register(string Name, string Email)
{
    return Content($"Name: {Name}, Email: {Email}");
}
```

When the user submits the form, Model Binding automatically maps the submitted form values to the action parameters.

### Comparison of the three data sources

| Source | Where data comes from | Example |
|--------|--------|--------|
| Form values | HTTP request form body | `Name=Ram` |
| Route values | URL route | `/Student/Details/101` |
| Query string | URL after `?` | `?name=Ram` |

**Exam tip\:** The order of these three sources is specifically listed in your reference book. Learn it in that order.

*Additional modern ASP.NET Core note\:* The textbook gives these three primary sources. Modern MVC also supports other binding sources, including request headers and files, and binding attributes such as `[FromRoute]`, `[FromQuery]` and `[FromBody]` can explicitly select a source.

## 4\. Model Binding with Complex Types

So far, we have passed simple values such as `int`, `string` and `bool`\.

But real applications often have many fields. Instead of creating a separate action parameter for every field, we can use a Model object.

This is called Model Binding with a complex type.

Your reference book uses a `Student` class as an example.

### 4.1 Create the Model

File\:

```text
Models/Student.cs
```

```csharp
namespace Unit4MvcDemo.Models;

public class Student
{
    public string Name { get; set; } = "";

    public string Email { get; set; } = "";

    public string Branch { get; set; } = "";

    public string Gender { get; set; } = "";

    public string Address { get; set; } = "";
}
```

### 4.2 Create the HTML form

The form has input elements\:

```html
<form method="post">

    <input type="text" name="Name" />

    <input type="email" name="Email" />

    <input type="text" name="Branch" />

    <input type="text" name="Gender" />

    <input type="text" name="Address" />

    <button type="submit">Create</button>

</form>
```

Notice that the input `name` attributes match the Model's property names.

For example\:

```html
<input type="text" name="Name" />
```

matches\:

```csharp
public string Name { get; set; }
```

### 4.3 Receive the Model in the Controller

```csharp
[HttpPost]
public IActionResult Create(Student student)
{
    return Content(
        $"Student Name: {student.Name}, Email: {student.Email}"
    );
}
```

What happens when the form is submitted?

1. The browser sends the form values to the server.
2. ASP.NET Core's Model Binder receives those values.
3. It creates a `Student` object.
4. It maps the submitted `Name` value to `student.Name`\.
5. It maps the submitted `Email` value to `student.Email`\.
6. It passes the completed object to `Create(Student student)`\.

**Form data**

`Name = Ram`

`Email = ram@example.com`

`Branch = CSIT`

ASP.NET Core Model Binder

**Student object**

`student.Name = "Ram"`

`student.Email = "ram@example.com"`

`student.Branch = "CSIT"`

**Create(Student student)**

This is one of the most useful features of ASP.NET Core MVC: it saves us from manually reading every form field and creating an object ourselves.

---

## 5\. Data Annotations

Now we understand how data enters a Model.

But what happens if a user submits\:

- An empty name?
- An invalid email address?
- A name containing 500 characters?
- A missing required field?

We need a way to define rules for our Model.

ASP.NET Core provides **Data Annotations** for this purpose.

### 5.1 What are Data Annotations?

Data Annotations are attributes applied to Model classes and properties to provide metadata.

They can define\:

- Validation rules.
- Display names.
- Data types.
- Formatting requirements.

They are defined in\:

```csharp
using System.ComponentModel.DataAnnotations;
```

For example\:

```csharp
using System.ComponentModel.DataAnnotations;

public class WebUser
{
    [Display(Name = "First Name")]
    public string FirstName { get; set; } = "";
}
```

Here\:

```csharp
[Display(Name = "First Name")]
```

changes the display label from `FirstName` to `First Name`\.

### 5.2 Important Data Annotation attributes

Your reference book introduces these validation attributes.

| Attribute | Purpose |
|--------|--------|
| `[Required]` | Requires a value |
| `[StringLength(25)]` | Limits string length to 25 characters |
| `[StringLength(50, MinimumLength = 3)]` | Sets maximum and minimum length |
| `[EmailAddress]` | Checks email-address format |
| `[Display(Name = "...")]` | Specifies a human-friendly display name |

Other useful attributes in modern ASP.NET Core include\:

| Attribute | Purpose |
|--------|--------|
| `[Range(1, 100)]` | Restricts a numeric value to a range |
| `[Phone]` | Checks phone-number format |
| `[Url]` | Checks URL format |
| `[Compare("Password")]` | Compares one property with another |
| `[MaxLength(50)]` | Specifies a maximum length |
| `[MinLength(3)]` | Specifies a minimum length |

### 5.3 Practical Data Annotation example

```csharp
using System.ComponentModel.DataAnnotations;

public class WebUser
{
    [Required]
    [StringLength(25)]
    public string FirstName { get; set; } = "";

    [Required]
    [StringLength(50, MinimumLength = 3)]
    public string LastName { get; set; } = "";

    [Required]
    [EmailAddress]
    public string MailAddress { get; set; } = "";
}
```

Let's understand the rules.

**FirstName\:**

```csharp
[Required]
[StringLength(25)]
```

- A value is required.
- The string must not exceed 25 characters.

**LastName\:**

```csharp
[Required]
[StringLength(50, MinimumLength = 3)]
```

- A value is required.
- Minimum length is 3.
- Maximum length is 50.

**MailAddress\:**

```csharp
[Required]
[EmailAddress]
```

- A value is required.
- The value must have a valid email-address format.

---

## 6\. Model Validation

Data Annotations define the rules. **Model Validation** checks whether the submitted Model satisfies those rules.

For example, suppose the user submits\:

```text
FirstName: Ram
LastName: Shrestha
MailAddress: invalid-email
```

The `EmailAddress` validation rule fails.

The Model is invalid.

### 6.1 What is ModelState?

`ModelState` is an object available in MVC controllers that stores information about model binding and validation.

It includes\:

- Values received during model binding.
- Binding errors.
- Validation errors.

The most important property is\:

```csharp
ModelState.IsValid
```

It returns\:

- `true` if model binding and validation have no errors.
- `false` if there are binding or validation errors.

### 6.2 Example from your reference book

The textbook demonstrates this Controller approach\:

```csharp
[HttpGet]
public IActionResult SimpleValidation()
{
    return View();
}

[HttpPost]
public IActionResult SimpleValidation(WebUser webUser)
{
    if (ModelState.IsValid)
    {
        return Content("Thank you!");
    }
    else
    {
        return Content("Model could not be validated!");
    }
}
```

Let's understand the flow.

1. GET request displays the form.
2. User fills the form.
3. POST request submits the data.
4. Model Binding creates the `WebUser` object.
5. Model Validation checks the Data Annotation rules.
6. `ModelState.IsValid` checks whether the submitted data is valid.
7. The Controller returns an appropriate result.

**Model Validation flow**

User submits form

Model Binding creates object

**Model Validation**

Checks Data Annotation rules

(Valid)

**IsValid = true**

Process the data

(Invalid)

**IsValid = false**

Show errors

## 7\. Displaying validation error messages

Your reference book explains that validation errors can be displayed using the `ValidationMessageFor()` HTML Helper.

Textbook-style example\:

```cshtml
@model WebUser

@using (var form = Html.BeginForm())
{
    <div>
        @Html.LabelFor(m => m.FirstName)
        @Html.TextBoxFor(m => m.FirstName)
        @Html.ValidationMessageFor(m => m.FirstName)
    </div>

    <div>
        @Html.LabelFor(m => m.LastName)
        @Html.TextBoxFor(m => m.LastName)
        @Html.ValidationMessageFor(m => m.LastName)
    </div>

    <div>
        @Html.LabelFor(m => m.MailAddress)
        @Html.TextBoxFor(m => m.MailAddress)
        @Html.ValidationMessageFor(m => m.MailAddress)
    </div>

    <input type="submit" value="Submit" />
}
```

Important methods\:

| HTML Helper | Purpose |
|--------|--------|
| `Html.BeginForm()` | Generates an HTML form |
| `Html.LabelFor()` | Generates a label for a Model property |
| `Html.TextBoxFor()` | Generates a text input |
| `Html.ValidationMessageFor()` | Displays the validation error for a property |

**Modern alternative\:** We can use Tag Helpers instead of HTML Helpers. Both approaches are supported.

---

## 8\. Complete practical implementation - Modern ASP.NET Core MVC

Now let's build a working registration form using everything we've learned.

We'll use your Arch Linux, VS Code and .NET CLI environment.

### Step 1: Create the project

```bash
dotnet new mvc -n ModelBindingDemo
cd ModelBindingDemo
code .
```

### Step 2: Create the Model

Create\:

```text
Models/Student.cs
```

```csharp
using System.ComponentModel.DataAnnotations;

namespace ModelBindingDemo.Models;

public class Student
{
    [Required]
    [StringLength(25)]
    [Display(Name = "Student Name")]
    public string Name { get; set; } = "";

    [Required]
    [EmailAddress]
    public string Email { get; set; } = "";

    [Required]
    [StringLength(20)]
    public string Branch { get; set; } = "";

    [Required]
    public string Address { get; set; } = "";
}
```

**Explanation\:**

- `Student` represents the student information.
- `[Required]` ensures a value is supplied.
- `[StringLength(25)]` limits the name length.
- `[EmailAddress]` checks the email format.
- `[Display]` changes the human-readable field label.

### Step 3: Create the Controller

Create\:

```text
Controllers/StudentController.cs
```

```csharp
using Microsoft.AspNetCore.Mvc;
using ModelBindingDemo.Models;

namespace ModelBindingDemo.Controllers;

public class StudentController : Controller
{
    [HttpGet]
    public IActionResult Register()
    {
        return View();
    }

    [HttpPost]
    [ValidateAntiForgeryToken]
    public IActionResult Register(Student student)
    {
        if (ModelState.IsValid)
        {
            return Content(
                $"Student {student.Name} registered successfully!"
            );
        }

        return View(student);
    }
}
```

**Explanation\:**

- GET `Register()` displays the registration form.
- POST `Register(Student student)` receives the submitted form.
- Model Binding automatically creates the Student object.
- `ModelState.IsValid` checks the validation rules.
- If valid, we display a success message.
- If invalid, we return the View with the submitted data so the user can correct it.

### Step 4: Create the View

Create\:

```text
Views/Student/Register.cshtml
```

```cshtml
@model ModelBindingDemo.Models.Student

<h1>Student Registration</h1>

<form asp-controller="Student"
      asp-action="Register"
      method="post">

    <div>
        <label asp-for="Name"></label>
        <input asp-for="Name" />
        <span asp-validation-for="Name"
              class="text-danger"></span>
    </div>

    <br />

    <div>
        <label asp-for="Email"></label>
        <input asp-for="Email" />
        <span asp-validation-for="Email"
              class="text-danger"></span>
    </div>

    <br />

    <div>
        <label asp-for="Branch"></label>
        <input asp-for="Branch" />
        <span asp-validation-for="Branch"
              class="text-danger"></span>
    </div>

    <br />

    <div>
        <label asp-for="Address"></label>
        <input asp-for="Address" />
        <span asp-validation-for="Address"
              class="text-danger"></span>
    </div>

    <br />

    <button type="submit">Register</button>

</form>

@section Scripts {
    <partial name="_ValidationScriptsPartial" />
}
```

The validation partial loads the client-side validation scripts included in the standard MVC template.

### Step 5: Run the application

```bash
dotnet run
```

Visit\:

```text
https://localhost:YOUR_PORT/Student/Register
```

Use the HTTPS port shown in your terminal.

[![Form Validation in ASP.NET Core - The Engineering Projects](https://images.openai.com/static-rsc-4/qO7_ywVYXXg-JfyIJkMOwDVdCtkk-sgCIA7p6HDt5M6Rd5ZkpUFaUlCqwghJuvd9bxKy2PKzrPQCqQzKz79WM8iWI8lPz2ck7fy2OE3ptoUt6fLEvMXtKPM8cRh-Qo5baAvxkoc0IX_QgwWOLOUyGrFYwzKGFO1iFYLCkWRK8hLyfKXxfgGt5sfpYnB1izPh?purpose=fullsize)](https://www.theengineeringprojects.com/2020/01/form-validation-in-asp-net-core.html)

### Step 6: Test the form

Try these cases\:

| Test | Expected result |
|--------|--------|
| Submit everything empty | Required validation errors |
| Enter an invalid email | Email validation error |
| Enter a valid name and email | Validation passes if other fields are valid |
| Enter all valid information | Success message |

**Important\:** Client-side validation improves user experience, but it is not a replacement for server-side validation. A user can bypass browser JavaScript, so the server must always validate submitted data.

---

## 9\. Textbook vs Modern Implementation

Your book uses HTML Helpers such as `Html.BeginForm()` and `Html.TextBoxFor()`\. In the modern implementation above, we used Tag Helpers.

| Textbook approach | Modern approach |
|--------|--------|
| `Html.BeginForm()` | `<form asp-action="Register">` |
| `Html.LabelFor()` | `<label asp-for="Name">` |
| `Html.TextBoxFor()` | `<input asp-for="Name">` |
| `Html.ValidationMessageFor()` | `<span asp-validation-for="Name">` |
| `ModelState.IsValid` | Still used |
| `[Required]` | Still used |
| `[EmailAddress]` | Still used |
| `Student student` action parameter | Still used |

**What changed?** Mostly the way we generate HTML.

**What remained the same?** Models, Model Binding, Data Annotations and server-side validation.

You do not need `Startup.cs` to use any of these features. They work with the modern MVC setup created by `dotnet new mvc`\.

---

## 10\. Examination preparation

(High-priority topic)

These topics are particularly important because they are explicitly in your syllabus and closely related to the MVC programming questions in your new-course paper.

### Important definitions to memorize

**Model\:** A Model is a C\# class that represents the data and related information used by an application.

**Model Binding\:** Model Binding is the process of extracting data from an HTTP request and mapping it to parameters of a Controller action method.

**Data Annotations\:** Data Annotations are attributes applied to Model classes or properties to define metadata such as validation rules and display information.

**Model Validation\:** Model Validation is the process of checking whether submitted data satisfies the validation rules defined for a Model.

**ModelState\:** ModelState stores information about model binding and validation, including errors.

### Short-answer questions

1. Define Model Binding in ASP.NET Core.
2. Explain the three primary HTTP request data sources used by Model Binding.
3. What is a complex type in Model Binding?
4. What are Data Annotations?
5. Explain `[Required]`, `[StringLength]` and `[EmailAddress]`\.
6. What is `ModelState.IsValid`?
7. Differentiate between Model Binding and Model Validation.

### Long-answer and programming questions

1. Explain Model Binding in ASP.NET Core MVC with suitable examples.
2. Explain Model Binding using route values, query strings and form values.
3. Explain Data Annotations and describe important validation attributes.
4. Explain Model Validation using `ModelState.IsValid`\.
5. Write an ASP.NET Core MVC application to accept student details and validate the submitted information.

---

## 11\. Quick revision quiz

**Model Binding &amp; Validation Quiz**

[Check answers]

---

## Unit 4 progress

| Topic | Status |
|--------|--------|
| Setting up environment | (Completed) |
| Controllers and Actions | (Completed) |
| Action Result Types | (Completed) |
| Rendering HTML with Views | (Completed) |
| Razor Syntax | (Completed) |
| Tag Helpers | (Completed) |
| Models | (Completed) |
| Model Binding | (Completed) |
| Model Validation | (Completed) |
| URL Routing and features | (Not started) |
| Web API Applications and JSON | (Not started) |
| Dependency Injection and IoC | (Not started) |

**Next\:** URL Routing and its features. We'll cover conventional routing, attribute routing, route templates, route constraints, optional parameters and route values, with practical examples.

## Response:
11/29/2026, 12:46:36 PM · gpt-6

> **Inspecting lesson source files**
>
>
> ****
>
> 
>
> **Inspected lesson files and analyzed accompanying images**
>
> 
>
> Worked for 1m 22s

# Unit 4 - URL Routing and Its Features

(Next topic) Reference textbook: Chapter 4, pp. 217-226

Let's understand routing from the beginning. Imagine you open this URL in your browser\:

```text
https://localhost:7000/Products/Details/15
```

How does ASP.NET Core know that it should execute the `Details()` action inside `ProductsController` and pass it the value `15`?

**Routing is responsible for that.**

## 1\. What is URL Routing?

According to the reference textbook, routing is the process by which ASP.NET Core\:

1. Inspects incoming URLs and maps them to controller actions.
2. Generates outgoing URLs that correspond to controller actions.

Routing is handled by **Routing Middleware**, available in the `Microsoft.AspNetCore.Routing` namespace.

Think of routing as a roadmap\:

- URL = destination information.
- Route = roadmap.
- Controller = destination department.
- Action = particular task inside that department.

For example\:

```text
/Products/Details/15
```

is interpreted as\:

| URL segment | Meaning |
|--------|--------|
| Products | Controller |
| Details | Action |
| 15 | ID parameter |

**Basic routing flow**

HTTP Request

Routing Middleware

Match URL with Route Pattern

Controller → Action

HTTP Response

## 2\. Important routing terminology

Before learning the two routing methods, understand these four terms from the textbook.

**A. Route**

A route contains information used to match an incoming URL. A route can contain\:

- Name
- URL pattern (template)
- Default values
- Constraints

Example\:

```text
{controller=Home}/{action=Index}/{id?}
```

**B. Route Collection**

A route collection is the collection of all routes registered in an application. The routing system searches this collection to find a matching route.

**C. Route Handler**

A route handler decides what to do after a matching route is found. In ASP.NET Core MVC, the textbook identifies `MvcRouteHandler` as the default MVC route handler.

**D. URL Pattern**

A URL pattern is a template against which an incoming URL is compared.

For example\:

```text
{controller=Home}/{action=Index}/{id?}
```

Here\:

- `{controller=Home}` - controller parameter, default value is `Home`\.
- `{action=Index}` - action parameter, default value is `Index`\.
- `{id?}` - optional ID parameter.

## 3\. Types of Routing

The reference textbook explains two main types\:

1. Convention-based routing
2. Attribute routing

### A. Convention-based Routing

Convention-based routing creates routes based on predefined conventions.

In the textbook's older ASP.NET Core approach, routes are configured in the `Configure()` method of `Startup.cs`\.

**Textbook approach - older ASP.NET Core**

```csharp
public void Configure(
    IApplicationBuilder app,
    IHostingEnvironment env)
{
    app.UseMvc(routes =>
    {
        routes.MapRoute(
            name: "default",
            template: "{controller=Home}/{action=Index}/{id?}"
        );
    });
}
```

Let's understand the route\:

```text
{controller=Home}/{action=Index}/{id?}
```

Consider these URLs\:

| URL | Controller | Action | ID |
|--------|--------|--------|--------|
| `/` | Home | Index | Not provided |
| `/Home` | Home | Index | Not provided |
| `/Home/Index` | Home | Index | Not provided |
| `/Products/List` | Products | List | Not provided |
| `/Products/Details/10` | Products | Details | 10 |

Notice that `/` works because the route has default values for the controller and action.

**Modern ASP.NET Core equivalent**

In modern ASP.NET Core, we configure conventional routing in `Program.cs`\:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllersWithViews();

var app = builder.Build();

app.UseRouting();

app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}"
);

app.Run();
```

The important difference\:

| Older textbook approach | Modern approach |
|--------|--------|
| `Startup.cs` | `Program.cs` |
| `Configure()` | Direct configuration in `Program.cs` |
| `app.UseMvc()` | `app.MapControllerRoute()` |
| `routes.MapRoute()` | `app.MapControllerRoute()` |

The concept is the same: define a URL pattern and map it to a controller action.

### B. Attribute Routing

Attribute routing creates routes using attributes placed directly on controllers or action methods.

It is useful when you want to define custom URLs for particular actions.

Example\:

```csharp
[Route("products")]
public class ProductsController : Controller
{
    [HttpGet("list")]
    public IActionResult List()
    {
        return Content("Product List");
    }

    [HttpGet("details/{id}")]
    public IActionResult Details(int id)
    {
        return Content("Product ID: " + id);
    }
}
```

Now consider\:

```text
/products/list
/products/details/15
```

The first URL executes `List()`\.

The second URL executes `Details()` and passes `15` as the `id`\.

**Modern ASP.NET Core\:** Attribute routing works with the same basic syntax. You can register controllers with `AddControllersWithViews()` and map attribute routes using `app.MapControllers()`\.

For example\:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllersWithViews();

var app = builder.Build();

app.MapControllers();

app.Run();
```

The controller and action attributes define the URLs.

## 4\. Understanding Route Parameters

Route parameters are values passed through URL segments.

Consider this route\:

```text
{controller=Home}/{action=Index}/{id?}
```

And this URL\:

```text
/Home/Index/10
```

The routing system extracts\:

```text
controller = Home
action     = Index
id         = 10
```

You can receive the ID in an action method\:

```csharp
public IActionResult Index(int id)
{
    return Content("Received ID: " + id);
}
```

When a user visits\:

```text
/Home/Index/10
```

The output is\:

```text
Received ID: 10
```

### Optional parameters

Look at this\:

```text
{id?}
```

The question mark (`?`\) indicates that the parameter is optional.

For example, both URLs can match the default route\:

```text
/Products/Details
/Products/Details/10
```

In the first URL, no ID is supplied. In the second, the ID is `10`\.

In modern C\#, you can give the action parameter a default value too\:

```csharp
public IActionResult Details(int? id)
{
    if (id == null)
        return Content("No ID received");

    return Content("Received ID: " + id);
}
```

### Route defaults

The textbook explains that defaults can be specified in two ways.

**Method 1: Inside the route pattern**

```csharp
"{controller=Home}/{action=Index}"
```

**Method 2: Through the defaults argument**

Older textbook syntax\:

```csharp
routes.MapRoute(
    name: "default",
    template: "{controller}/{action}",
    defaults: new
    {
        controller = "Home",
        action = "Index"
    }
);
```

Both approaches provide default values for missing route parameters.

## 5\. Constant segments vs route parameters

This is an important distinction in the textbook.

A route parameter is written inside curly braces\:

```text
{controller}
```

A constant segment is written as ordinary text\:

```text
admin
```

Compare\:

```text
{admin}/{controller=Home}/{action=Index}
```

Here, `admin` is a route parameter.

But\:

```text
admin/{controller=Home}/{action=Index}
```

Here, `admin` is a constant segment. The URL must begin with the word `admin`\.

For example\:

| URL | Constant-segment route matches? |
|--------|--------|
| `/admin` | Yes |
| `/admin/Home` | Yes |
| `/Home` | No |
| `/products` | No |

## 6\. Multiple Routes and Route Order

An ASP.NET Core application can have multiple routes.

The textbook explains that route matching starts at the top of the route collection and stops when it finds the first match.

Example of older textbook syntax\:

```csharp
app.UseMvc(routes =>
{
    routes.MapRoute(
        name: "secure",
        template: "secure",
        defaults: new
        {
            controller = "Admin",
            action = "Index"
        });

    routes.MapRoute(
        name: "default",
        template: "{controller=Home}/{action=Index}"
    );
});
```

Here\:

- `/secure` maps to `AdminController` and its `Index()` action.
- `/` maps to `HomeController` and its `Index()` action.

**Important\:** Route order matters in the textbook's example. A broad route placed before a more specific route may match first and prevent the intended route from being reached.

For modern ASP.NET Core, route matching and endpoint selection have additional precedence rules, especially with attribute routes. Still, putting specific conventional routes before general ones is a useful practice.

## 7\. Route Constraints - Additional modern explanation

The textbook mentions constraints as part of a route, but the inspected routing pages do not explain them in detail.

A route constraint restricts which values are accepted for a route parameter.

Example\:

```csharp
app.MapControllerRoute(
    name: "default",
    pattern: "products/{id:int}",
    defaults: new { controller = "Products", action = "Details" }
);
```

Here, `{id:int}` means that the ID must be an integer for the route to match.

Other common constraints include\:

| Constraint | Meaning |
|--------|--------|
| `int` | Integer |
| `bool` | Boolean |
| `datetime` | Date and time |
| `guid` | GUID |
| `alpha` | Alphabetic characters |
| `min(1)` | Minimum value 1 |
| `max(100)` | Maximum value 100 |
| `length(5)` | Exactly 5 characters |

Example\:

```text
/products/15    → Matches
/products/abc   → Does not match
```

Remember: a route constraint helps select a route; it is not a replacement for validating user input.

## 8\. Practical: Create a Routing Demo on Arch Linux

Let's create a small MVC application using your .NET CLI and VS Code.

**Step 1 - Create the project**

```bash
dotnet new mvc -n RoutingDemo
cd RoutingDemo
code .
```

**Step 2 - Open `Controllers/HomeController.cs`**

Replace its content with\:

```csharp
using Microsoft.AspNetCore.Mvc;

namespace RoutingDemo.Controllers;

public class HomeController : Controller
{
    public IActionResult Index()
    {
        return Content("Welcome to Home Page");
    }

    public IActionResult About()
    {
        return Content("About Page");
    }

    public IActionResult Details(int id)
    {
        return Content($"Product ID: {id}");
    }
}
```

**Step 3 - Check `Program.cs`**

Make sure conventional routing is configured\:

```csharp
app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");
```

**Step 4 - Run the application**

```bash
dotnet run
```

Open the localhost address shown in your terminal and test these paths\:

| URL path | Expected output |
|--------|--------|
| `/` | Welcome to Home Page |
| `/Home/Index` | Welcome to Home Page |
| `/Home/About` | About Page |
| `/Home/Details/25` | Product ID: 25 |

You have now implemented conventional routing.

---

## 9\. Exam-oriented notes

**Important definitions to memorize**

- **Routing\:** Process of mapping incoming URLs to controller actions and generating outgoing URLs.
- **Route\:** A rule containing a URL pattern, defaults and constraints used to match requests.
- **Route Collection\:** Collection of registered routes in an application.
- **Route Handler\:** Component responsible for handling a matched route.
- **Convention-based Routing\:** Routing defined using predefined conventions and route patterns.
- **Attribute Routing\:** Routing defined using attributes on controllers and action methods.
- **Route Parameter\:** A variable part of a URL enclosed in curly braces.
- **Route Constraint\:** A condition restricting the values accepted by a route parameter.

**Likely examination questions**

| Question | Priority |
|--------|--------|
| Define URL routing and explain how it works in ASP.NET Core. | High |
| Explain convention-based routing with an example. | High |
| Differentiate convention-based and attribute routing. | High |
| Explain route parameters, defaults and optional parameters. | High |
| What are Route Collection and Route Handler? | Medium |
| Explain multiple routes and the importance of route order. | Medium |
| What are route constraints? Give examples. | Medium |

**Convention-based vs Attribute Routing**

| Convention-based | Attribute |
|--------|--------|
| Uses predefined route patterns. | Uses attributes on controllers/actions. |
| Usually configured centrally. | Configured near controller/action code. |
| Good for consistent application-wide URL structures. | Good for custom URL structures. |
| Example: `MapControllerRoute()` | Example: `[HttpGet("details/{id}")]` |

## 10\. Quick self-check

**Routing mini quiz** (/4 answered)

[Check answers]

---

(URL Routing completed)

**Unit 4 progress**

- Completed\: Environment, Controllers, Actions, Views, Razor, Tag Helpers, Models, Model Binding, Model Validation, URL Routing.
- **Remaining\:** Web API Applications and JSON, Dependency Injection and IoC Containers.

Next, we'll study **Web API Applications and JSON**, including how to build API controllers, return JSON responses, and extract movie and genre information from JSON-the kind of programming question that appeared in your 2082 paper.

## Response:
11/29/2026, 12:52:33 PM · gpt-6

> **Inspecting PDF Pages and Metadata**
>
>
> ****
>
> 
>
> **Inspected PDF metadata and analyzed rendered pages 64-78**
>
> 
>
> Worked for 1m 4s

# Unit 4 - Web API Applications and JSON

(Next topic) Reference textbook: Chapter 4, pp. 227-232

This topic is especially important because your **2082 examination paper** included a programming question about extracting movie and genre information from JSON.

We'll learn two connected concepts\:

1. ASP.NET Core Web API - creating HTTP endpoints that return data.
2. JSON - representing, sending, receiving, and extracting data.

## 1\. What is a Web API?

An API stands for **Application Programming Interface**\.

A Web API allows different applications to communicate over HTTP.

Imagine you are building a movie application\:

- A browser or mobile application requests movie information.
- Your ASP.NET Core Web API receives the request.
- The API retrieves the movie data.
- It returns the data, usually in JSON format.
- The client displays that information.

For example, a client sends\:

```http
GET /api/movies
```

The API responds\:

```json
[
  {
    "id": 1,
    "title": "Interstellar",
    "genre": "Science Fiction"
  },
  {
    "id": 2,
    "title": "Inception",
    "genre": "Science Fiction"
  }
]
```

The API returns data rather than a complete HTML web page.

### MVC Controller vs Web API Controller

| MVC Controller | Web API Controller |
|--------|--------|
| Primarily handles web page requests. | Handles HTTP API requests. |
| Commonly returns HTML Views. | Commonly returns JSON or other data. |
| Uses `Controller` as its base class. | Commonly uses `ControllerBase`\. |
| Can use Razor Views. | Does not need Razor Views. |

The textbook explains that the `Controller` class derives from `ControllerBase` and adds support for Views. Therefore, a typical API controller derives from `ControllerBase`\.

## 2\. REST and HTTP methods

The textbook introduces REST, which stands for **Representational State Transfer**\.

REST is an architectural style used to design web services. A REST-style API commonly uses HTTP methods to perform operations on resources.

For example, consider a `Movie` resource.

| HTTP method | Purpose | Example |
|--------|--------|--------|
| GET | Retrieve data | Get all movies |
| POST | Create new data | Add a movie |
| PUT | Replace/update data | Update a movie |
| PATCH | Partially update data | Change movie title |
| DELETE | Delete data | Remove a movie |

Example endpoints\:

```text
GET     /api/movies
GET     /api/movies/1
POST    /api/movies
PUT     /api/movies/1
PATCH   /api/movies/1
DELETE  /api/movies/1
```

**Remember\:** REST is not a programming language or a protocol. It is an architectural style for designing network-based services.

## 3\. Creating Web API Controllers

The textbook identifies three important characteristics of an API controller\:

1. It should have the `[ApiController]` attribute.
2. It should derive from `ControllerBase` rather than `Controller`\.
3. It should use attribute routing, for example `[Route("someURL/[controller]")]`\.

### Textbook approach

The textbook gives this general structure\:

```csharp
[ApiController]
[Route("someURL/[controller]")]
public class ExampleController : ControllerBase
{
}
```

Let's understand the attributes\:

- `[ApiController]`\: Identifies the class as an API controller and enables API-specific behavior.
- `[Route(...)]`\: Defines the URL pattern for accessing the controller.
- `ControllerBase`\: Provides methods and properties useful for handling HTTP requests without adding View support.

### What does `[controller]` mean?

Suppose you write\:

```csharp
[Route("api/[controller]")]
public class MoviesController : ControllerBase
{
}
```

ASP.NET Core replaces `[controller]` with the controller name without the `Controller` suffix.

So the route becomes\:

```text
/api/movies
```

This is called a route token.

### Important ControllerBase methods

The textbook specifically lists these methods\:

| Method | Purpose |
|--------|--------|
| `BadRequest()` | Returns HTTP 400 - Bad Request |
| `NotFound()` | Returns HTTP 404 - Not Found |
| `PhysicalFile()` | Returns a physical file |

Modern API controllers also commonly use\:

- `Ok()` - HTTP 200.
- `CreatedAtAction()` - HTTP 201.
- `NoContent()` - HTTP 204.
- `Unauthorized()` - HTTP 401.

## 4\. Modern practical - Build a Movie Web API

Now let's implement a simple API using your Arch Linux environment and .NET CLI.

**Step 1: Create the project**

```bash
dotnet new webapi -n MovieApi
cd MovieApi
code .
```

This creates a modern ASP.NET Core Web API project.

**Step 2: Create a Models folder**

Inside the project, create\:

```text
MovieApi/
├── Controllers/
├── Models/
│   └── Movie.cs
├── Program.cs
└── MovieApi.csproj
```

**Step 3: Create `Models/Movie.cs`**

```csharp
namespace MovieApi.Models;

public class Movie
{
    public int Id { get; set; }

    public string Title { get; set; } = "";

    public string Genre { get; set; } = "";
}
```

This is our model, representing a movie.

**Step 4: Create `Controllers/MoviesController.cs`**

```csharp
using Microsoft.AspNetCore.Mvc;
using MovieApi.Models;

namespace MovieApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class MoviesController : ControllerBase
{
    private static readonly List<Movie> movies = new()
    {
        new Movie
        {
            Id = 1,
            Title = "Interstellar",
            Genre = "Science Fiction"
        },
        new Movie
        {
            Id = 2,
            Title = "Inception",
            Genre = "Science Fiction"
        },
        new Movie
        {
            Id = 3,
            Title = "Titanic",
            Genre = "Romance"
        }
    };

    [HttpGet]
    public IActionResult GetMovies()
    {
        return Ok(movies);
    }

    [HttpGet("{id}")]
    public IActionResult GetMovie(int id)
    {
        var movie = movies.FirstOrDefault(m => m.Id == id);

        if (movie == null)
            return NotFound();

        return Ok(movie);
    }
}
```

**Step 5: Check `Program.cs`**

A modern Web API project normally registers controllers and maps their routes\:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();

var app = builder.Build();

app.MapControllers();

app.Run();
```

If your generated project already has extra configuration, keep it. The important parts for this example are `AddControllers()` and `MapControllers()`\.

**Step 6: Run the application**

```bash
dotnet run
```

Your terminal will show a localhost address. Use that address with these paths\:

| Endpoint | Expected result |
|--------|--------|
| `/api/movies` | All movies in JSON |
| `/api/movies/1` | Interstellar details |
| `/api/movies/2` | Inception details |
| `/api/movies/99` | 404 Not Found |

For example, you can test using curl\:

```bash
curl http://localhost:5000/api/movies
```

Replace port `5000` with the actual port printed by your application.

Note: This example stores movies in an in-memory list. Data is not permanently saved and resets when the application restarts.

## 5\. What is JSON?

JSON stands for **JavaScript Object Notation**\.

It is a lightweight text-based format used to store and exchange data between applications.

JSON is language-independent. Although its name contains JavaScript, C\#, Python, Java, PHP and many other languages can work with JSON.

Example\:

```json
{
  "id": 1,
  "title": "Interstellar",
  "genre": "Science Fiction",
  "year": 2014
}
```

### JSON data types

| JSON type | Example |
|--------|--------|
| String | `"title": "Interstellar"` |
| Number | `"year": 2014` |
| Boolean | `"available": true` |
| Object | `"movie": {"id": 1}` |
| Array | `"genres": ["Action", "Drama"]` |
| Null | `"director": null` |

### JSON object vs JSON array

**JSON object** uses curly braces `{ }`\:

```json
{
  "name": "Sachin",
  "age": 22
}
```

**JSON array** uses square brackets `[ ]`\:

```json
[
  "Action",
  "Drama",
  "Comedy"
]
```

An array can also contain multiple objects\:

```json
[
  {
    "title": "Interstellar",
    "genre": "Science Fiction"
  },
  {
    "title": "Titanic",
    "genre": "Romance"
  }
]
```

## 6\. JSON support in ASP.NET Core

The textbook explains that ASP.NET Core provides built-in JSON support through the `System.Text.Json` namespace.

It highlights these capabilities\:

- Serializing objects into JSON.
- Deserializing JSON into objects.
- Reading and writing JSON text encoded as UTF-8.
- Creating an in-memory Document Object Model (DOM) for accessing JSON elements.
- High performance and low memory allocation.

**What are serialization and deserialization?**

**Serialization**

C\# Object

Serialize

JSON Text

---

**Deserialization**

JSON Text

Deserialize

C\# Object

### A. Serialization example

```csharp
using System.Text.Json;

var movie = new
{
    Id = 1,
    Title = "Interstellar",
    Genre = "Science Fiction"
};

string json = JsonSerializer.Serialize(movie);

Console.WriteLine(json);
```

Output\:

```json
{"Id":1,"Title":"Interstellar","Genre":"Science Fiction"}
```

Here, `JsonSerializer.Serialize()` converts the C\# object into JSON text.

### B. Deserialization example

Suppose we receive this JSON\:

```json
{
  "Id": 1,
  "Title": "Interstellar",
  "Genre": "Science Fiction"
}
```

First, create a C\# model\:

```csharp
public class Movie
{
    public int Id { get; set; }
    public string Title { get; set; } = "";
    public string Genre { get; set; } = "";
}
```

Then deserialize\:

```csharp
using System.Text.Json;

string json = """
{
    "Id": 1,
    "Title": "Interstellar",
    "Genre": "Science Fiction"
}
""";

Movie? movie = JsonSerializer.Deserialize<Movie>(json);

Console.WriteLine(movie?.Title);
Console.WriteLine(movie?.Genre);
```

Output\:

```text
Interstellar
Science Fiction
```

`JsonSerializer.Deserialize<Movie>()` converts JSON text into a C\# `Movie` object.

## 7\. Exam practical - Extract Movie and Genre from JSON

This is directly relevant to the JSON programming question in your 2082 paper.

Suppose the following JSON is given\:

```json
{
  "movie": "Interstellar",
  "genre": {
    "name": "Science Fiction",
    "category": "Adventure"
  }
}
```

The question asks us to extract the movie name and genre information.

We can use `JsonDocument` from `System.Text.Json`\.

**Complete C\# program\:**

```csharp
using System;
using System.Text.Json;

class Program
{
    static void Main()
    {
        string json = """
        {
            "movie": "Interstellar",
            "genre": {
                "name": "Science Fiction",
                "category": "Adventure"
            }
        }
        """;

        using JsonDocument document =
            JsonDocument.Parse(json);

        JsonElement root = document.RootElement;

        string movie =
            root.GetProperty("movie").GetString()!;

        JsonElement genre =
            root.GetProperty("genre");

        string genreName =
            genre.GetProperty("name").GetString()!;

        string category =
            genre.GetProperty("category").GetString()!;

        Console.WriteLine("Movie: " + movie);
        Console.WriteLine("Genre: " + genreName);
        Console.WriteLine("Category: " + category);
    }
}
```

Output\:

```text
Movie: Interstellar
Genre: Science Fiction
Category: Adventure
```

### Understand the important lines

| Code | Meaning |
|--------|--------|
| `JsonDocument.Parse(json)` | Parses the JSON string. |
| `document.RootElement` | Gets the root JSON element. |
| `GetProperty("movie")` | Finds the movie property. |
| `GetString()` | Reads its string value. |
| `GetProperty("genre")` | Finds the nested genre object. |
| `using` | Ensures the JSON document is disposed after use. |

**Important exam concept\:** `genre` is a nested JSON object. Therefore, we first retrieve the `genre` object and then retrieve its `name` and `category` properties.

### Another approach: Deserialize into a model

You can also use strongly typed C\# classes\:

```csharp
using System.Text.Json;

public class Genre
{
    public string Name { get; set; } = "";
    public string Category { get; set; } = "";
}

public class Movie
{
    public string MovieName { get; set; } = "";
    public Genre Genre { get; set; } = new();
}

class Program
{
    static void Main()
    {
        string json = """
        {
            "movieName": "Interstellar",
            "genre": {
                "name": "Science Fiction",
                "category": "Adventure"
            }
        }
        """;

        Movie? movie = JsonSerializer.Deserialize<Movie>(
            json,
            new JsonSerializerOptions
            {
                PropertyNameCaseInsensitive = true
            });

        Console.WriteLine(movie?.MovieName);
        Console.WriteLine(movie?.Genre.Name);
        Console.WriteLine(movie?.Genre.Category);
    }
}
```

This second method is useful when the JSON structure is known and you want to work with C\# objects.

## 8\. JSON Patch - Updating Part of a Resource

The textbook also introduces **JSON Patch**\.

JSON Patch is a format for describing changes to a JSON document without sending the entire document again.

For example, suppose the original object is\:

```json
{
  "firstName": "Jim",
  "lastName": "Smith"
}
```

You want to change only the first name.

A JSON Patch request can be\:

```json
[
  {
    "op": "replace",
    "path": "/firstName",
    "value": "Bob"
  }
]
```

Meaning\:

- `op`\: Operation to perform.
- `path`\: Property to modify.
- `value`\: New value.

The textbook demonstrates operations such as applying a `JsonPatchDocument` using `ApplyTo()`\.

A simplified example of the idea\:

```csharp
[HttpPatch("update")]
public IActionResult Update(
    [FromBody] JsonPatchDocument<Person> patch)
{
    var person = new Person
    {
        FirstName = "Jim",
        LastName = "Smith"
    };

    patch.ApplyTo(person);

    return Ok(person);
}
```

This is an illustrative example. A complete modern JSON Patch implementation requires configuring the appropriate JSON Patch services/package and validating the patch before applying it.

**Remember\:** JSON Patch is useful when you need to update only selected properties instead of sending the complete resource.

## 9\. New features of ASP.NET Core Web API (Textbook)

The textbook lists these features\:

| Feature | Explanation |
|--------|--------|
| Cross-platform | Runs on Windows, Linux and macOS. |
| Backward compatibility | Supports existing application compatibility scenarios. |
| Faster | Improved performance compared with previous versions. |
| Static content | Static files such as CSS, JavaScript and images can be served from `wwwroot`\. |

The book also introduces SignalR as a library for real-time communication between server and clients. For example, when server data changes, connected clients can receive updates.

Version note: The textbook discusses ASP.NET Core 2.x and .NET Core 3.0-era APIs. Modern ASP.NET Core still supports the core Web API, JSON and SignalR concepts, but some setup and package details have changed.

---

## 10\. Exam revision notes

**Important definitions**

- **Web API\:** A set of HTTP endpoints that allows applications to communicate and exchange data.
- **REST\:** Representational State Transfer, an architectural style for designing network-based services.
- **API Controller\:** A controller designed to handle HTTP API requests and return data.
- **JSON\:** JavaScript Object Notation, a lightweight text format for exchanging data.
- **Serialization\:** Converting an object into JSON text.
- **Deserialization\:** Converting JSON text into an object.
- **JSON Patch\:** A format for describing partial modifications to a JSON document.
- **SignalR\:** A library that enables real-time communication between servers and clients.

**Important differences**

| JSON serialization | JSON deserialization |
|--------|--------|
| Object → JSON | JSON → Object |
| Uses `Serialize()` | Uses `Deserialize<T>()` |
| Converts data to text | Converts text to data |

**Likely examination questions**

| Question | Priority |
|--------|--------|
| What is Web API? Explain API controllers. | High |
| Differentiate MVC Controller and API Controller. | High |
| Explain REST and its HTTP methods. | High |
| What is JSON? Explain its data types. | High |
| Explain serialization and deserialization with C\# examples. | High |
| Write a C\# program to extract movie and genre information from JSON. | Very high |
| What is JSON Patch? Explain with an example. | Medium |
| Explain the features of ASP.NET Core Web API. | Medium |
| What is SignalR? | Medium |

## 11\. Quick self-check

**Web API and JSON quiz** (/5 answered)

[Check answers]

---

(Web API and JSON completed)

## Unit 4 progress

- Completed\: Environment, Controllers and Actions, Action Results, Views, Razor, Tag Helpers, Models, Model Binding, Model Validation, URL Routing, Web API and JSON.
- **Remaining\:** Dependency Injection (DI) and Inversion of Control (IoC) Containers.

Next topic: **Dependency Injection and IoC Containers** - we'll cover why DI is needed, constructor injection, service registration, Transient/Scoped/Singleton lifetimes, and the difference between the textbook's `Startup.cs` and modern `Program.cs`\.

## Response:
11/29/2026, 1:11:55 PM · gpt-6

> ****
>
> 
>
> **Inspecting PDF Pages and Source Files**
>
>
> **Inspected source files and analyzed rendered PDF pages 73–78**
>
> 
>
> Worked for 46s

# Unit 4 - Dependency Injection and IoC Containers

(Final topic of Unit 4) Reference textbook: Chapter 4, pp. 232-238

This is an important ASP.NET Core topic. It may initially sound complicated, but the main idea is simple\:

**Instead of creating objects yourself inside a class, you let ASP.NET Core provide the objects your class needs.**

Let's understand it from the fundamentals.

## 1\. First, understand the problem

Imagine you are developing a website that needs to log information.

You create a class called `HomeController`, which needs a logger.

A simple approach is\:

```csharp
public class HomeController : Controller
{
    public IActionResult Index()
    {
        MyConsoleLogger logger = new MyConsoleLogger();

        logger.Info("Home page opened");

        return View();
    }
}
```

This works, but there is a problem.

The controller is directly creating its dependency\:

```csharp
new MyConsoleLogger();
```

Now imagine you want to replace `MyConsoleLogger` with `FileLogger`\.

You may have to modify the controller itself.

This creates tight coupling.

**Tight coupling** means that one class is strongly dependent on another concrete class.

A better approach is to depend on an interface rather than a specific implementation.

## 2\. What is Dependency Injection (DI)?

**Dependency Injection is a design technique in which the required objects (dependencies) of a class are provided from outside instead of being created by that class itself.**

Let's improve our previous example.

First, create an interface\:

```csharp
public interface ILog
{
    void Info(string message);
}
```

Now create an implementation\:

```csharp
public class MyConsoleLogger : ILog
{
    public void Info(string message)
    {
        Console.WriteLine(message);
    }
}
```

Now our controller depends on the interface `ILog`, not directly on `MyConsoleLogger`\.

```csharp
public class HomeController : Controller
{
    private readonly ILog _log;

    public HomeController(ILog log)
    {
        _log = log;
    }

    public IActionResult Index()
    {
        _log.Info("Home page opened");

        return View();
    }
}
```

Notice this\:

```csharp
public HomeController(ILog log)
```

The controller does not create the logger. It receives the logger through its constructor.

This is called **Dependency Injection**\.

**How dependency injection works**

`HomeController` needs `ILog`

Requests the dependency

**ASP.NET Core IoC Container**

Checks registered services

Provides an implementation

`MyConsoleLogger`

`HomeController` uses the logger

### Advantages of Dependency Injection

1. **Loose coupling\:** Classes depend on abstractions rather than specific implementations.
2. **Easy testing\:** You can provide a fake or mock implementation during testing.
3. **Maintainability\:** You can replace implementations without significantly changing dependent classes.
4. **Reusability\:** Services can be shared by different parts of an application.
5. **Centralized management\:** The application container manages the creation and lifetime of services.

## 3\. What is Inversion of Control (IoC)?

**Inversion of Control (IoC) is a design principle in which control over creating and managing dependencies is transferred from a class to an external framework or container.**

Normally, a class creates its own dependencies.

With IoC, an external system manages them.

For example\:

- Without IoC: `HomeController` creates `MyConsoleLogger`\.
- With IoC: ASP.NET Core creates or obtains `MyConsoleLogger` and provides it to `HomeController`\.

### Difference between DI and IoC

| IoC | DI |
|--------|--------|
| Inversion of Control is a design principle. | Dependency Injection is a technique for implementing IoC. |
| Transfers control to an external system. | Supplies required dependencies from outside. |
| Broader concept. | One way to achieve IoC. |

**Remember for the exam\:** DI is a technique used to achieve IoC. They are related, but they are not exactly the same thing.

## 4\. Built-in IoC Container in ASP.NET Core

This is a major section of your reference textbook.

ASP.NET Core includes a built-in IoC container.

The textbook describes it as a simple, built-in container that supports constructor injection by default.

It uses two important interfaces\:

- `IServiceCollection`
- `IServiceProvider`

### A. IServiceCollection

`IServiceCollection` is used to register services with the IoC container.

Think of it as a list of services that the application needs.

For example\:

```csharp
services.AddTransient<ILog, MyConsoleLogger>();
```

This registers `MyConsoleLogger` as an implementation of `ILog`\.

### B. IServiceProvider

`IServiceProvider` is used to obtain registered services from the container.

For example\:

```csharp
var logger = serviceProvider.GetService<ILog>();
```

This requests an instance of the registered `ILog` service.

### Important textbook classes and interfaces

| Name | Purpose |
|--------|--------|
| `IServiceCollection` | Interface used to register services. |
| `IServiceProvider` | Interface used to retrieve services. |
| `ServiceCollection` | Implements `IServiceCollection`\. |
| `ServiceProvider` | Implements `IServiceProvider`\. |
| `ServiceDescriptor` | Describes a service registration. |
| `ServiceCollectionServiceExtensions` | Provides registration methods such as `AddSingleton()`\. |
| `ServiceCollectionContainerBuilderExtensions` | Provides `BuildServiceProvider()`\. |

You don't need to memorize the internal implementation of every class immediately. Understand the two interfaces first.

## 5\. Registering Application Services

The textbook uses an interface called `ILog` and an implementation called `MyConsoleLogger`\.

Let's follow the textbook approach.

**Textbook approach - older ASP.NET Core**

Interface\:

```csharp
public interface ILog
{
    void Info(string str);
}
```

Implementation\:

```csharp
public class MyConsoleLogger : ILog
{
    public void Info(string str)
    {
        Console.WriteLine(str);
    }
}
```

Now register the service inside `Startup.cs`\:

```csharp
public class Startup
{
    public void ConfigureServices(
        IServiceCollection services)
    {
        services.Add(
            new ServiceDescriptor(
                typeof(ILog),
                new MyConsoleLogger()
            )
        );
    }
}
```

The important parts\:

- `ConfigureServices()` registers application services.
- `IServiceCollection` holds service registrations.
- `ServiceDescriptor` describes the service type and its implementation.
- `ILog` is the service type.
- `MyConsoleLogger` is the implementation.

The textbook's particular registration using an already-created instance makes that instance shared. In modern code, the clearer equivalent is `AddSingleton()`\.

## 6\. Understanding Service Lifetimes

(Very important for exams)

When you register a service, you must decide how long its instance should live.

The textbook explains three service lifetimes\:

1. Singleton
2. Transient
3. Scoped

Let's understand each one.

### A. Singleton

A singleton service creates one instance and shares that instance throughout the application's lifetime.

Example\:

```csharp
services.AddSingleton<ILog, MyConsoleLogger>();
```

Imagine 100 users visit your website. The same registered logger instance is shared when requested.

**Singleton**

One service instance

User 1

User 2

User 3

All use the same service instance.

Use it for services that are safe to share and whose state is suitable for application-wide use.

### B. Transient

A transient service creates a new instance every time the service is requested from the container.

Example\:

```csharp
services.AddTransient<ILog, MyConsoleLogger>();
```

If three separate requests for the service are made, three instances are created.

**Transient**

Instance 1

Request 1

Instance 2

Request 2

Instance 3

Request 3

Each service resolution gets a new instance.

Use it when you need a fresh, lightweight service instance each time.

### C. Scoped

A scoped service creates one instance per scope.

In a typical ASP.NET Core web application, a scope corresponds to one HTTP request.

Example\:

```csharp
services.AddScoped<ILog, MyConsoleLogger>();
```

Suppose three users send three separate HTTP requests\:

- Request 1 gets one instance.
- Request 2 gets another instance.
- Request 3 gets another instance.

However, if the same scoped service is requested multiple times within one HTTP request, the same instance is reused.

**Scoped**

**Request 1**

Instance 1

**Request 2**

Instance 2

**Request 3**

Instance 3

One service instance per HTTP request scope.

Scoped is particularly useful for Entity Framework Core `DbContext`, which is normally registered as scoped.

### Compare all three lifetimes

| Feature | Singleton | Transient | Scoped |
|--------|--------|--------|--------|
| Instance creation | One shared instance | New instance each resolution | One per scope |
| HTTP requests | Shared across requests | New when requested | Shared within each request |
| Lifetime | Application | Each resolution | Scope |
| Common example | Shared configuration/cache service | Lightweight helper | Database context |

**Easy way to remember\:**

- Singleton = One for the whole application.
- Transient = New every time requested.
- Scoped = One for each HTTP request scope.

Important: A singleton service must be designed for concurrent use if multiple requests share it. Also, avoid injecting a scoped service directly into a singleton because its lifetime would be incorrectly extended.

## 7\. Extension Methods for Service Registration

The textbook explains that ASP.NET Core provides three extension methods for registering services.

| Method | Lifetime |
|--------|--------|
| `AddSingleton()` | Singleton |
| `AddTransient()` | Transient |
| `AddScoped()` | Scoped |

**Textbook approach - older ASP.NET Core**

```csharp
public void ConfigureServices(
    IServiceCollection services)
{
    services.AddSingleton<ILog, MyConsoleLogger>();

    services.AddTransient<ILog, MyConsoleLogger>();

    services.AddScoped<ILog, MyConsoleLogger>();
}
```

This code demonstrates all three registration methods. In an actual application, you would normally register a given service abstraction once with the intended lifetime.

## 8\. Constructor Injection

The textbook explains that once a service is registered, the IoC container automatically performs constructor injection when the service type is included as a constructor parameter.

Example\:

```csharp
public class HomeController : Controller
{
    private readonly ILog _log;

    public HomeController(ILog log)
    {
        _log = log;
    }

    public IActionResult Index()
    {
        _log.Info("Executing Home/Index");

        return View();
    }
}
```

The important point is that we don't write\:

```csharp
new MyConsoleLogger();
```

ASP.NET Core provides the required implementation automatically.

**Why is constructor injection preferred?**

- Dependencies are clearly visible.
- Required dependencies are supplied when the object is created.
- Testing becomes easier.
- It avoids manually locating services throughout the code.

## 9\. Other Injection Methods in the Textbook

Apart from constructor injection, the textbook discusses these approaches.

### A. Action Method Injection

Sometimes a service is required in only one controller action.

The textbook demonstrates the `[FromServices]` attribute\:

```csharp
public class HomeController : Controller
{
    public IActionResult Index(
        [FromServices] ILog log)
    {
        log.Info("Index method executing");

        return View();
    }
}
```

Here, the logger is injected directly into the action method.

In modern ASP.NET Core, this approach is still supported.

### B. Property Injection

The textbook states that the built-in IoC container does not support property injection by default.

For example, it does not automatically inject a service into an ordinary property like this\:

```csharp
public ILog Logger { get; set; }
```

You would need a third-party container or another explicit mechanism.

### C. Getting Services Manually

The textbook also explains that services can be accessed manually using\:

```csharp
HttpContext.RequestServices
```

Example\:

```csharp
var services = HttpContext.RequestServices;

var logger = services.GetService<ILog>();
```

However, the textbook recommends constructor injection instead of retrieving services manually.

**Exam point\:** Constructor injection is the preferred method in ASP.NET Core.

---

## 10\. Modern ASP.NET Core - DI without Startup.cs

Now let's connect the textbook with your modern .NET SDK.

Your textbook uses the older hosting model\:

- `Startup.cs`
- `ConfigureServices()`
- `Configure()`
- `IServiceCollection`

Modern ASP.NET Core commonly uses a single `Program.cs` file.

### Textbook approach - older ASP.NET Core

```csharp
public class Startup
{
    public void ConfigureServices(
        IServiceCollection services)
    {
        services.AddScoped<ILog, MyConsoleLogger>();

        services.AddControllersWithViews();
    }

    public void Configure(IApplicationBuilder app)
    {
        app.UseRouting();

        app.UseEndpoints(endpoints =>
        {
            endpoints.MapDefaultControllerRoute();
        });
    }
}
```

The service is registered in `ConfigureServices()`\.

### Modern approach - current ASP.NET Core

In `Program.cs`\:

```csharp
var builder = WebApplication.CreateBuilder(args);

// Register services
builder.Services.AddControllersWithViews();

builder.Services.AddScoped<ILog, MyConsoleLogger>();

var app = builder.Build();

// Configure middleware
app.UseRouting();

app.MapDefaultControllerRoute();

app.Run();
```

Notice the changes\:

| Older textbook | Modern ASP.NET Core |
|--------|--------|
| `Startup.cs` | `Program.cs` |
| `ConfigureServices()` | `builder.Services` |
| `IServiceCollection services` | `builder.Services` |
| `services.AddScoped()` | `builder.Services.AddScoped()` |
| `Configure()` | Middleware configured directly in `Program.cs` |
| `IApplicationBuilder app` | `WebApplication app` |

**What remains the same?**

The basic DI concepts remain unchanged\:

- Register services.
- Define their lifetimes.
- Request dependencies through constructors.
- Let the IoC container provide implementations.

Also, `IServiceCollection` still exists in modern ASP.NET Core. It is simply accessed through `builder.Services`\.

---

## 11\. Practical: Build a Dependency Injection Demo

Let's implement the textbook logger example using modern ASP.NET Core MVC.

**Step 1 - Create project**

```bash
dotnet new mvc -n DependencyInjectionDemo
cd DependencyInjectionDemo
code .
```

**Step 2 - Create a folder called `Services`**

Inside it, create `ILog.cs`\:

```csharp
namespace DependencyInjectionDemo.Services;

public interface ILog
{
    void Info(string message);
}
```

**Step 3 - Create `MyConsoleLogger.cs`**

```csharp
namespace DependencyInjectionDemo.Services;

public class MyConsoleLogger : ILog
{
    public void Info(string message)
    {
        Console.WriteLine("LOG: " + message);
    }
}
```

**Step 4 - Register the service in `Program.cs`**

Add these lines before `builder.Build()`\:

```csharp
builder.Services.AddScoped<ILog, MyConsoleLogger>();
```

For example\:

```csharp
using DependencyInjectionDemo.Services;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllersWithViews();

builder.Services.AddScoped<ILog, MyConsoleLogger>();

var app = builder.Build();

app.UseRouting();
app.UseAuthorization();

app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");

app.Run();
```

**Step 5 - Inject the service into `HomeController.cs`**

```csharp
using Microsoft.AspNetCore.Mvc;
using DependencyInjectionDemo.Services;

namespace DependencyInjectionDemo.Controllers;

public class HomeController : Controller
{
    private readonly ILog _log;

    public HomeController(ILog log)
    {
        _log = log;
    }

    public IActionResult Index()
    {
        _log.Info("Home page opened!");

        return Content("Dependency Injection is working!");
    }
}
```

**Step 6 - Run the application**

```bash
dotnet run
```

Open the localhost URL displayed in your terminal.

You should see\:

```text
Dependency Injection is working!
```

Check your terminal too. It should display\:

```text
LOG: Home page opened!
```

(Practical complete)

You have now implemented\:

1. An interface.
2. A service implementation.
3. Service registration.
4. Constructor injection.
5. Dependency resolution by the ASP.NET Core container.

---

## 12\. Exam-oriented revision

### Important definitions

- **Dependency Injection\:** A technique in which required dependencies are supplied to a class from outside.
- **IoC\:** A design principle that transfers control of object creation and dependency management to an external framework or container.
- **IoC Container\:** A component that registers, creates, resolves and manages services.
- **IServiceCollection\:** Interface used to register services.
- **IServiceProvider\:** Interface used to retrieve registered services.
- **Service Lifetime\:** Defines how long a service instance exists and how it is shared.
- **Constructor Injection\:** Technique of providing dependencies through a class constructor.
- **Action Method Injection\:** Providing a dependency directly to a controller action method, commonly using `[FromServices]`\.

### Important exam questions

| Question | Priority |
|--------|--------|
| Define Dependency Injection and explain its advantages. | Very high |
| What is IoC? Explain the difference between DI and IoC. | High |
| Explain the built-in IoC container in ASP.NET Core. | High |
| Explain Singleton, Transient and Scoped service lifetimes. | Very high |
| Explain constructor injection with a suitable example. | Very high |
| Explain action method injection. | Medium |
| Differentiate `IServiceCollection` and `IServiceProvider`\. | High |
| Explain how to register application services in ASP.NET Core. | High |
| Explain the different methods of service injection. | Medium |

### Important diagram to reproduce in the exam

```text
          Application
               |
               v
       Requests a service
               |
               v
        IoC Container
               |
        Checks registered
            services
               |
               v
       Creates/obtains object
               |
               v
       Injects dependency
               |
               v
       Application uses it
```

## 13\. Quick self-check

**DI and IoC mini quiz** (/6 answered)

[Check answers]

---

(Unit 4 completed)

You have now covered all the topics in Unit 4\:

| Topic | Status |
|--------|--------|
| Setting up environment | (Done) |
| Controllers and Actions | (Done) |
| Action Result Types | (Done) |
| Views and Razor Syntax | (Done) |
| Tag Helpers | (Done) |
| Models, Binding and Validation | (Done) |
| URL Routing | (Done) |
| Web API and JSON | (Done) |
| Dependency Injection and IoC | (Done) |

**Next: Unit 5 - Working with Database.**

We'll begin with ADO.NET fundamentals: Connection, Command, DataReader and DataAdapter classes. Then we'll move to ORM, Entity Framework Core, `DbContext`, and CRUD operations. We'll also solve the past-paper programming question about retrieving books whose price is greater than 1000.

## Response:
11/29/2026, 4:20:19 PM · gpt-6

> **Listing Unit 5 Archive Contents**
>
>
> ****
>
> 
>
> **Listed Unit 5 archive contents**
>
> 
>
> **Searched conversation files for exact source**
>
> 
>
> **Inspecting attached ZIP files locally**
>
>
> **Inspected attached ZIP files locally**
>
> 
>
> **Materialized file for programmatic use**
>
> 
>
> **Listing Unit 5 Archive Contents**
>
>
> **Inspected Unit 5 archive PDFs and rendered pages for analysis**
>
> 
>
> Worked for 4m 24s

# Unit 5 - Working with Database

(Unit 5 started) Reference textbook: Chapter 5, pp. 239 onward

We've finished Unit 4, which focused on building web applications using ASP.NET Core MVC. Now we'll learn how those applications store, retrieve, update and delete data.

Imagine you're building an online bookstore. Your application needs to\:

- Store book information.
- Display all available books.
- Find books by their ID.
- Update book prices.
- Delete books that are no longer available.

For these operations, we need a **database**\.

We'll study this unit in two major parts\:

1. ADO.NET - connecting C\# applications to databases and executing SQL commands.
2. Entity Framework Core - working with databases using C\# objects instead of writing SQL for every operation.

Today, we'll begin with ADO.NET.

# Part 1 - ADO.NET

## 1\. What is a Database?

According to the reference textbook, a database is an organized collection of structured information or data, typically stored electronically in a computer system.

The main purpose of a database is to store, retrieve and manage large amounts of information.

For example, a bookstore database might contain a `Books` table\:

| BookId | Title | Author | Price |
|--------|--------|--------|--------|
| 1 | C\# Basics | John | 800 |
| 2 | ASP.NET Core | Mark | 1500 |
| 3 | Database Systems | Peter | 1200 |
| 4 | Programming in C | Alex | 900 |

Here\:

- Table = Books
- Rows = Individual books
- Columns = BookId, Title, Author, Price

### What is SQL?

SQL stands for **Structured Query Language**\.

It is used to communicate with relational databases.

Examples\:

```sql
-- Retrieve all books
SELECT * FROM Books;

-- Insert a book
INSERT INTO Books VALUES (5, 'C# Advanced', 'David', 1800);

-- Update a book price
UPDATE Books
SET Price = 2000
WHERE BookId = 5;

-- Delete a book
DELETE FROM Books
WHERE BookId = 5;
```

The textbook mentions several database systems\:

- SQL Server
- Oracle
- MySQL
- MongoDB
- PostgreSQL
- Sybase
- Informix

It also introduces SQL Server as a relational database management system (RDBMS) developed and marketed by Microsoft.

## 2\. What is ADO.NET?

**ADO.NET is a data-access technology in the .NET platform used by applications to connect to databases, execute commands and retrieve or modify data.**

In simple terms\:

ADO.NET acts as a bridge between your C\# application and a database.

For example\:

**C\# Application**

ASP.NET Core / Console / Windows application

**ADO.NET**

Connection, Command, DataReader, DataAdapter, DataSet

**Database**

SQL Server / Oracle / Other data sources

The textbook explains that ADO.NET is used by different .NET applications, including\:

- ASP.NET Web Applications
- Console Applications
- Windows Applications

## 3\. ADO.NET Connection Architectures

The reference textbook identifies two types of connection architectures.

### A. Connected Architecture

In connected architecture, the application remains connected to the database throughout the data-processing operation.

For example\:

1. Application opens a database connection.
2. Executes a SQL query.
3. Reads the returned data.
4. Closes the connection.

**Connected architecture**

Open database connection

Execute SQL query

Read/process data while connected

Close database connection

The textbook's `Connection`, `Command` and `DataReader` classes are commonly used for connected data access.

### B. Disconnected Architecture

In disconnected architecture, the application connects to the database, retrieves data, and then disconnects.

The application works with a temporary copy of the data on its own side.

The textbook identifies `DataSet` as the temporary data storage used in this architecture.

**Disconnected architecture**

Connect to database

Retrieve data using DataAdapter

Store data in DataSet

Disconnect and work with local data

### Difference between Connected and Disconnected Architecture

| Connected | Disconnected |
|--------|--------|
| Connection remains open while processing. | Connection is opened to retrieve or update data, then closed. |
| Commonly uses DataReader. | Commonly uses DataSet and DataAdapter. |
| Data is read directly from the database. | Data is held in local memory. |
| Suitable for forward-only reading. | Useful for working with in-memory data. |

**Exam tip\:** This difference is worth preparing as a short-answer or comparison question.

## 4\. Important Classes in ADO.NET

Your reference textbook identifies five important classes\:

1. Connection Class
2. Command Class
3. DataReader Class
4. DataAdapter Class
5. DataSet Class

Let's understand each one carefully.

### A. Connection Class

The Connection class is used to establish a connection between a .NET application and a database.

For SQL Server, the textbook uses\:

```csharp
SqlConnection
```

Example\:

```csharp
using System.Data.SqlClient;

string connectionString =
    "Server=localhost;Database=SampleDb;Integrated Security=True;";

SqlConnection con = new SqlConnection(connectionString);

con.Open();

Console.WriteLine("Connected successfully");

con.Close();
```

Explanation\:

| Code | Purpose |
|--------|--------|
| `SqlConnection` | Creates a connection object. |
| `connectionString` | Contains database connection details. |
| `Open()` | Opens the database connection. |
| `Close()` | Closes the connection. |

### What is a Connection String?

A connection string contains the information required to connect to a database.

The textbook identifies key/value pairs such as\:

- Server - database server name or IP address.
- Database - database name.
- User Id - database username.
- Password - database password.

Example using SQL authentication\:

```csharp
string connectionString =
    "Server=localhost;Database=SampleDb;User Id=myuser;Password=mypassword;";
```

Example using Windows authentication (as shown in the textbook)\:

```csharp
string connectionString =
    "Server=localhost;Database=SampleDb;Integrated Security=True;";
```

**Important\:** Never hardcode real database passwords into source code or commit them to GitHub. Use configuration and secrets management.

### B. Command Class

The Command class is used to store and execute SQL statements or stored procedures.

For SQL Server, the textbook uses\:

```csharp
SqlCommand
```

Example\:

```csharp
SqlCommand cmd = new SqlCommand(
    "SELECT * FROM Books",
    con
);
```

Here\:

- SQL statement = `SELECT * FROM Books`
- Connection = `con`

The textbook describes four important command execution methods\:

| Method | Purpose |
|--------|--------|
| `ExecuteReader()` | Executes a query and returns a DataReader for reading rows. |
| `ExecuteNonQuery()` | Executes INSERT, UPDATE, DELETE and other commands that do not return a row result set. Returns affected row count in typical DML use. |
| `ExecuteScalar()` | Returns a single value: first column of the first row. |
| `ExecuteXmlReader()` | SQL Server-specific method that returns an XML reader. |

Let's understand the three most important methods.

**1\. ExecuteReader()**

Used when you want to retrieve multiple rows.

```csharp
SqlDataReader reader = cmd.ExecuteReader();
```

**2\. ExecuteNonQuery()**

Used when you want to insert, update or delete data.

```csharp
int rows = cmd.ExecuteNonQuery();
```

**3\. ExecuteScalar()**

Used when you want a single value, such as the total number of books.

```csharp
object? result = cmd.ExecuteScalar();
```

For example\:

```sql
SELECT COUNT(*) FROM Books;
```

If the database contains 20 books, `ExecuteScalar()` returns `20`\.

### C. DataReader Class

The DataReader class is used to retrieve data from a database.

For SQL Server, the textbook uses\:

```csharp
SqlDataReader
```

Important characteristics\:

- Reads data in a forward-only manner.
- Provides a read-only stream of rows.
- Works with the Command class.
- Reads one record at a time using `Read()`\.

Example\:

```csharp
SqlDataReader reader = cmd.ExecuteReader();

while (reader.Read())
{
    Console.WriteLine(reader["Title"]);
}
```

The `Read()` method moves to the next row and returns `true` if a row is available.

Important properties and methods from the textbook\:

| Property / Method | Purpose |
|--------|--------|
| `FieldCount` | Number of columns. |
| `HasRows` | Indicates whether results contain rows. |
| `IsClosed` | Indicates whether the reader is closed. |
| `RecordsAffected` | Number of affected rows for applicable commands. |
| `Item[String]` | Gets a value using the column name. |
| `Item[Int32]` | Gets a value using the column index. |
| `Read()` | Reads the next row. |
| `Close()` | Closes the reader. |
| `GetString()` | Reads a string value. |
| `GetInt32()` | Reads an integer value. |
| `GetDecimal()` | Reads a decimal value. |
| `NextResult()` | Moves to the next result set. |

### D. DataAdapter Class

The DataAdapter class acts as a bridge between a database and a DataSet.

For SQL Server, the textbook uses\:

```csharp
SqlDataAdapter
```

It is useful in disconnected architecture.

Its main jobs are\:

1. Retrieve data from the database.
2. Fill a DataSet or DataTable.
3. Send changes back to the database when configured with the appropriate commands.

Example\:

```csharp
SqlDataAdapter adapter =
    new SqlDataAdapter("SELECT * FROM Books", con);

DataSet ds = new DataSet();

adapter.Fill(ds, "Books");
```

Here\:

- `SqlDataAdapter` executes the query.
- `DataSet` stores the retrieved data.
- `Fill()` loads the data into the DataSet.

### E. DataSet Class

The DataSet class is an in-memory collection of data tables.

The textbook describes it as the heart of ADO.NET's disconnected architecture.

A DataSet can contain\:

- Multiple DataTable objects.
- DataColumn collections.
- DataRow collections.
- Relations between DataTable objects.

Think of a DataSet as a small temporary database stored in application memory.

For example, it may contain\:

```text
DataSet
  |
  |--- DataTable: Books
  |       |--- DataRows
  |       |--- DataColumns
  |
  |--- DataTable: Authors
          |--- DataRows
          |--- DataColumns
```

### Quick comparison of all five classes

| Class | Main purpose |
|--------|--------|
| Connection | Connects to the database. |
| Command | Executes SQL commands. |
| DataReader | Reads rows in a forward-only manner. |
| DataAdapter | Transfers data between database and DataSet. |
| DataSet | Stores data in memory. |

## 5\. Complete ADO.NET Program - Retrieve Data

The textbook demonstrates connecting to SQL Server, executing a SELECT query, reading rows and displaying the result.

Let's understand that complete process.

### Textbook approach - older ADO.NET

The textbook uses\:

```csharp
using System.Data.SqlClient;
```

Its example follows this sequence\:

1. Create a `SqlConnection`\.
2. Open the connection.
3. Create a `SqlCommand`\.
4. Execute the SQL query using `ExecuteReader()`\.
5. Read rows using `Read()`\.
6. Display the data.
7. Close the connection.

Example\:

```csharp
using System;
using System.Data.SqlClient;

class Program
{
    static void Main()
    {
        string connectionString =
            "Server=localhost;Database=SampleDb;Integrated Security=True;";

        using SqlConnection con =
            new SqlConnection(connectionString);

        try
        {
            con.Open();

            string query = "SELECT * FROM Books";

            using SqlCommand cmd =
                new SqlCommand(query, con);

            using SqlDataReader reader =
                cmd.ExecuteReader();

            while (reader.Read())
            {
                Console.WriteLine(
                    reader["Title"] + " " +
                    reader["Price"]
                );
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine(ex.Message);
        }
    }
}
```

`using` ensures that the connection, command and reader are disposed of automatically when execution leaves their scope, including when an exception occurs.

### Modern .NET equivalent

Your current .NET SDK uses modern .NET. The older `System.Data.SqlClient` provider is no longer the preferred choice for new SQL Server applications.

Use the newer `Microsoft.Data.SqlClient` provider.

Create a console project\:

```bash
dotnet new console -n AdoNetDemo
cd AdoNetDemo
```

Install the package\:

```bash
dotnet add package Microsoft.Data.SqlClient
```

Then use\:

```csharp
using System;
using Microsoft.Data.SqlClient;

class Program
{
    static void Main()
    {
        string connectionString =
            "Server=localhost;Database=SampleDb;Integrated Security=True;TrustServerCertificate=True;";

        using SqlConnection con =
            new SqlConnection(connectionString);

        try
        {
            con.Open();

            string query = "SELECT * FROM Books";

            using SqlCommand cmd =
                new SqlCommand(query, con);

            using SqlDataReader reader =
                cmd.ExecuteReader();

            while (reader.Read())
            {
                Console.WriteLine(
                    $"{reader["Title"]} - {reader["Price"]}"
                );
            }
        }
        catch (SqlException ex)
        {
            Console.WriteLine("Database error: " + ex.Message);
        }
    }
}
```

The core ADO.NET concepts remain the same\:

| Textbook | Modern .NET |
|--------|--------|
| `System.Data.SqlClient` | `Microsoft.Data.SqlClient` |
| `SqlConnection` | `SqlConnection` |
| `SqlCommand` | `SqlCommand` |
| `SqlDataReader` | `SqlDataReader` |
| `ExecuteReader()` | `ExecuteReader()` |

The main provider namespace/package has changed. The basic database programming pattern remains similar.

Environment note: This example requires an accessible SQL Server instance and a valid connection string. The textbook's Windows authentication example is Windows-specific; on Arch Linux, choose an authentication method supported by your SQL Server setup. You do not need to install Visual Studio.

## 6\. Past-paper programming question - Books with Price Greater Than 1000

(Very important)

Your 2082 examination paper includes an ADO.NET programming question asking you to fetch books whose price is greater than 1000.

Suppose the database contains this table\:

**Books**

| BookId | Title | Price |
|--------|--------|--------|
| 1 | C\# Basics | 800 |
| 2 | ASP.NET Core | 1500 |
| 3 | Database Systems | 1200 |
| 4 | Programming in C | 900 |

The SQL query is\:

```sql
SELECT * FROM Books
WHERE Price > 1000;
```

Expected result\:

| BookId | Title | Price |
|--------|--------|--------|
| 2 | ASP.NET Core | 1500 |
| 3 | Database Systems | 1200 |

### Complete ADO.NET answer - Modern .NET

```csharp
using System;
using Microsoft.Data.SqlClient;

class Program
{
    static void Main()
    {
        string connectionString =
            "Server=localhost;Database=BookStore;Integrated Security=True;TrustServerCertificate=True;";

        using SqlConnection con =
            new SqlConnection(connectionString);

        try
        {
            con.Open();

            string query =
                "SELECT * FROM Books WHERE Price > @Price";

            using SqlCommand cmd =
                new SqlCommand(query, con);

            cmd.Parameters.AddWithValue("@Price", 1000);

            using SqlDataReader reader =
                cmd.ExecuteReader();

            while (reader.Read())
            {
                Console.WriteLine(
                    reader["Title"] + " - " +
                    reader["Price"]
                );
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine(ex.Message);
        }
    }
}
```

**Why did we use `@Price`?**

Instead of directly putting `1000` inside the SQL string, we used a parameter.

```csharp
cmd.Parameters.AddWithValue("@Price", 1000);
```

This is called a parameterized query. It helps protect against SQL injection and handles values more safely.

For an exam answer, remember these essential statements\:

```csharp
SqlConnection con = new SqlConnection(connectionString);

con.Open();

SqlCommand cmd = new SqlCommand(
    "SELECT * FROM Books WHERE Price > 1000", con);

SqlDataReader reader = cmd.ExecuteReader();

while (reader.Read())
{
    Console.WriteLine(reader["Title"]);
}

con.Close();
```

This is the simplified textbook-style pattern. In real applications, use `using` blocks and parameterized SQL.

---

## 7\. Exam-oriented revision

### Important definitions

- **ADO.NET\:** .NET data-access technology used to connect applications to databases and retrieve or modify data.
- **Connected Architecture\:** Architecture in which an application remains connected to the database while processing data.
- **Disconnected Architecture\:** Architecture in which data is retrieved and stored locally so that the application can work without keeping the database connection open.
- **Connection Class\:** Establishes a connection between an application and a database.
- **Command Class\:** Stores and executes SQL statements or stored procedures.
- **DataReader\:** Reads database records in a forward-only, read-only manner.
- **DataAdapter\:** Transfers data between a database and DataSet.
- **DataSet\:** In-memory collection of DataTable objects.

### Important exam questions

| Question | Priority |
|--------|--------|
| What is ADO.NET? Explain its architecture. | Very high |
| Explain connected and disconnected architecture. | Very high |
| Explain the five important ADO.NET classes. | Very high |
| Differentiate DataReader and DataSet. | High |
| Explain the methods of the Command class. | High |
| Write a C\# program to connect to SQL Server using ADO.NET. | High |
| Write a program to retrieve books with price greater than 1000. | Very high |
| What is a connection string? Explain its components. | Medium |

### ADO.NET architecture - memorize this diagram

```text
          .NET APPLICATION
                 |
                 v
              ADO.NET
                 |
       +---------+---------+
       |                   |
       v                   v
 CONNECTED              DISCONNECTED
 ARCHITECTURE           ARCHITECTURE
       |                   |
       v                   v
   Connection           DataAdapter
       |                   |
       v                   v
    Command              DataSet
       |
       v
   DataReader
       |
       v
    DATABASE
```

---

## 8\. Quick self-check

**ADO.NET mini quiz** (/5 answered)

[Check answers]

---

(ADO.NET fundamentals completed)

### Unit 5 progress

| Topic | Status |
|--------|--------|
| Database introduction | (Done) |
| ADO.NET | (Done) |
| Connected and Disconnected Architecture | (Done) |
| Connection, Command, DataReader | (Done) |
| DataAdapter and DataSet | (Done) |
| ORM | Not started |
| Entity Framework Core | Not started |
| CRUD operations | Not started |

**Next lesson\:** ORM (Object-Relational Mapping) and Entity Framework Core. We'll understand why developers use an ORM instead of writing SQL manually for every database operation, then create models, a `DbContext`, configure a database provider and perform CRUD operations.

## Response:
11/29/2026, 5:00:14 PM · gpt-6

> **Inspected EF Core source and located related reference files**
>
> 
>
> **Inspecting extracted zip paths**
>
>
> **Inspected extracted zip paths**
>
> 
>
> **Searched archives for Unit 5 chapter terms**
>
> 
>
> Worked for 2m 13s

# Unit 5: Working with Database - Part 2

## Object-Relational Mapping (ORM) and Entity Framework Core

We have completed ADO.NET. Now we move to ORM and Entity Framework Core (EF Core), the next topics in Unit 5.

Your syllabus specifically includes ORM, EF Core, choosing a database provider, data models, data context, and CRUD operations. These topics also connect to the 2082 examination question asking **why ORM is needed**\.

## 1\. What is ORM?

First, remember that applications commonly use two different ways to represent data\:

**In C\#\:** We work with objects and classes.

```csharp
public class Student
{
    public int Id { get; set; }
    public string Name { get; set; }
    public int Age { get; set; }
}
```

**In a relational database\:** We work with tables, rows, and columns.

| Id | Name | Age |
|--------|--------|--------|
| 1 | Ram | 21 |
| 2 | Sita | 22 |

The problem is that C\# uses objects, while a relational database uses tables. We need a way to connect these two different representations.

**Object-Relational Mapping (ORM)** is a programming technique that maps objects in an object-oriented programming language to tables in a relational database.

In simple words\:

> ORM allows us to work with database records using C\# objects instead of writing SQL queries for every database operation.

**How ORM maps objects to database tables**

**C\# object**

Student instance

`Id = 1`

`Name = "Ram"`

`Age = 21`

**Database row**

Students table

`Id: 1`

`Name: Ram`

`Age: 21`

ORM performs the mapping

## 2\. Why do we need ORM?

Without ORM, developers often write SQL queries manually and map the returned database values into C\# objects.

For example, using ADO.NET\:

```csharp
string query = "SELECT * FROM Students";

using SqlCommand command = new SqlCommand(query, connection);

using SqlDataReader reader = command.ExecuteReader();

while (reader.Read())
{
    Student student = new Student
    {
        Id = Convert.ToInt32(reader["Id"]),
        Name = reader["Name"].ToString(),
        Age = Convert.ToInt32(reader["Age"])
    };

    Console.WriteLine(student.Name);
}
```

Notice that we manually\:

1. Write the SQL query.
2. Execute the command.
3. Read each database row.
4. Convert database values into C\# types.
5. Create Student objects.

An ORM can handle much of this mapping automatically.

### Advantages of ORM

1. **Less SQL code\:** Reduces the need to write repetitive SQL queries.
2. **Object-oriented development\:** Allows developers to work with C\# objects.
3. **Productivity\:** Simplifies common database operations.
4. **Maintainability\:** Makes database-related code easier to organize.
5. **Database provider support\:** Many ORMs can work with different database systems through providers.
6. **Relationship handling\:** Can represent relationships between database tables as object relationships.
7. **LINQ support\:** EF Core allows querying data using C\# LINQ expressions.

### ORM vs ADO.NET

| ADO.NET | ORM |
|--------|--------|
| Data access technology | Object-relational mapping technique |
| Often requires manually written SQL | Can generate SQL automatically |
| Uses classes such as Connection, Command and DataReader | Uses mapped objects and ORM-specific classes |
| Developer handles much of the data mapping | ORM handles much of the mapping |
| Provides direct, lower-level database access | Provides a higher-level object-oriented abstraction |

**Important\:** ORM does not mean SQL disappears completely. It can generate SQL internally, and developers can still use SQL when needed.

## 3\. What is Entity Framework Core?

**Entity Framework Core (EF Core)** is an open-source, cross-platform Object-Relational Mapper (ORM) for .NET applications.

It allows developers to interact with databases using .NET objects and LINQ instead of writing SQL for every operation.

For example, instead of manually writing\:

```sql
SELECT * FROM Students;
```

We can write\:

```csharp
var students = context.Students.ToList();
```

EF Core translates the LINQ query into an appropriate database query and retrieves the results.

### Important EF Core components

There are three important components to understand before creating an EF Core application\:

1. Database Provider
2. Data Model
3. Data Context (`DbContext`\)

## 4\. Three important components of EF Core

### A. Database Provider

A database provider is the component that allows EF Core to communicate with a particular database system.

Different database systems use different providers.

| Database | EF Core provider package |
|--------|--------|
| SQL Server | `Microsoft.EntityFrameworkCore.SqlServer` |
| SQLite | `Microsoft.EntityFrameworkCore.Sqlite` |
| PostgreSQL | `Npgsql.EntityFrameworkCore.PostgreSQL` |
| MySQL | Provider-specific packages, such as Pomelo |

For example, if your application uses SQL Server, you need the SQL Server provider. If it uses SQLite, you need the SQLite provider.

The provider translates EF Core operations into database-specific commands.

### B. Data Model (Entity)

A data model represents the structure of the data that the application wants to store in the database.

For example\:

```csharp
public class Student
{
    public int Id { get; set; }

    public string Name { get; set; } = "";

    public int Age { get; set; }
}
```

This class is an entity model.

EF Core can map this class to a database table.

| C\# model | Database |
|--------|--------|
| `Student` class | `Students` table |
| `Id` property | `Id` column |
| `Name` property | `Name` column |
| `Age` property | `Age` column |
| Student object | Table row |

The exact table and column names can be configured; these are the conventional names used in this example.

### C. Data Context (`DbContext`\)

This is one of the most important EF Core concepts.

`DbContext` represents a session with the database. It coordinates database operations and tracks changes made to entity objects.

Example\:

```csharp
using Microsoft.EntityFrameworkCore;

public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options)
        : base(options)
    {
    }

    public DbSet<Student> Students { get; set; }
}
```

Let's understand the important parts.

**`AppDbContext : DbContext`**

- `AppDbContext` is our application-specific context class.
- `DbContext` is the base class provided by EF Core.
- Inheriting from `DbContext` gives our class EF Core database functionality.

**`DbContextOptions<AppDbContext>`**

Contains configuration options for this context, such as which database provider and connection string to use.

**`DbSet<Student> Students`**

Represents the collection of Student entities that EF Core can query and save.

You can think of it as representing the `Students` database table.

### How these three components work together

**Data Model**

Student class and its properties

**DbContext**

Manages entities and database operations

**Database Provider**

Translates operations for the selected database

**Database**

Stores the actual records

## 5\. Practical: Creating an EF Core application

Let's create a small application that stores student records in a SQLite database.

I'm using SQLite for this demonstration because it works locally on Arch Linux without requiring you to install and configure a separate database server.

The same EF Core concepts apply when using SQL Server or other supported providers.

### Step 1: Create the project

Open your terminal\:

```bash
dotnet new console -n EFCoreDemo
cd EFCoreDemo
code .
```

### Step 2: Install EF Core packages

Install the SQLite provider\:

```bash
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
```

For database migrations, install the design package\:

```bash
dotnet add package Microsoft.EntityFrameworkCore.Design
```

Install the EF Core CLI tool\:

```bash
dotnet tool install --global dotnet-ef
```

If it is already installed, update it\:

```bash
dotnet tool update --global dotnet-ef
```

Make sure the EF Core package major version is compatible with your project's target framework. Check it using\:

```bash
dotnet --version
cat EFCoreDemo.csproj
```

### Step 3: Create the Student model

Create a file named `Student.cs`\.

```csharp
public class Student
{
    public int Id { get; set; }

    public string Name { get; set; } = "";

    public int Age { get; set; }
}
```

This defines the structure of our Student entity.

### Step 4: Create the database context

Create `AppDbContext.cs`\.

```csharp
using Microsoft.EntityFrameworkCore;

public class AppDbContext : DbContext
{
    public AppDbContext(
        DbContextOptions<AppDbContext> options)
        : base(options)
    {
    }

    public DbSet<Student> Students { get; set; }
}
```

Here, `Students` represents the collection of student records managed by EF Core.

### Step 5: Configure and use EF Core

Replace the contents of `Program.cs` with\:

```csharp
using Microsoft.EntityFrameworkCore;

var options = new DbContextOptionsBuilder<AppDbContext>()
    .UseSqlite("Data Source=students.db")
    .Options;

using var context = new AppDbContext(options);

context.Database.EnsureCreated();

var student = new Student
{
    Name = "Ram",
    Age = 21
};

context.Students.Add(student);

context.SaveChanges();

Console.WriteLine("Student saved successfully!");
```

Let's understand the important lines.

| Code | Purpose |
|--------|--------|
| `DbContextOptionsBuilder` | Builds context configuration |
| `UseSqlite()` | Selects SQLite as the database provider |
| `Data Source=students.db` | Specifies the database file |
| `new AppDbContext(options)` | Creates the database context |
| `EnsureCreated()` | Creates the database if it does not exist |
| `Students.Add(student)` | Adds a new entity to the context |
| `SaveChanges()` | Saves pending changes to the database |

**Important distinction\:** `EnsureCreated()` is useful for this small demonstration. It does not use EF Core migrations. For an application where the database schema will evolve, use migrations instead.

### Step 6: Run the program

```bash
dotnet run
```

Expected output\:

```text
Student saved successfully!
```

A database file named `students.db` will be created in your project directory.

## 6\. CRUD operations using EF Core

CRUD stands for\:

- **C - Create\:** Insert new records.
- **R - Read\:** Retrieve existing records.
- **U - Update\:** Modify existing records.
- **D - Delete\:** Remove records.

These are the four basic operations performed on database records.

Let's implement all four operations using the same project.

Replace `Program.cs` with this complete example\:

```csharp
using Microsoft.EntityFrameworkCore;

var options = new DbContextOptionsBuilder<AppDbContext>()
    .UseSqlite("Data Source=students.db")
    .Options;

using var context = new AppDbContext(options);

context.Database.EnsureCreated();

// CREATE
var student = new Student
{
    Name = "Ram",
    Age = 21
};

context.Students.Add(student);
context.SaveChanges();

Console.WriteLine("Student created!");

// READ
var students = context.Students.ToList();

Console.WriteLine("\nAll Students:");

foreach (var s in students)
{
    Console.WriteLine($"{s.Id} - {s.Name} - {s.Age}");
}

// UPDATE
var existingStudent = context.Students
    .FirstOrDefault(s => s.Name == "Ram");

if (existingStudent != null)
{
    existingStudent.Age = 22;
    context.SaveChanges();

    Console.WriteLine("\nStudent updated!");
}

// DELETE
var studentToDelete = context.Students
    .FirstOrDefault(s => s.Name == "Ram");

if (studentToDelete != null)
{
    context.Students.Remove(studentToDelete);
    context.SaveChanges();

    Console.WriteLine("\nStudent deleted!");
}
```

### Explanation of CRUD methods

| Method | Purpose |
|--------|--------|
| `Add()` | Adds a new entity |
| `ToList()` | Retrieves query results as a list |
| `FirstOrDefault()` | Retrieves the first matching entity, or null |
| `SaveChanges()` | Saves tracked changes to the database |
| `Remove()` | Marks an entity for deletion |

**Very important concept: `SaveChanges()`**

When you add, update, or remove an entity, EF Core tracks the change. The change is sent to the database when you call\:

```csharp
context.SaveChanges();
```

For example\:

```csharp
student.Age = 22;
context.SaveChanges();
```

The first line changes the object in memory. The second line persists the change in the database.

### Execution flow

**C\# application**

**DbContext**

Tracks entity changes and executes queries

**EF Core database provider**

Translates operations into database commands

**SQLite database**

## 7\. Database creation approaches: EnsureCreated vs Migrations

You should understand this distinction because it is useful when developing real applications.

**EnsureCreated()\:**

```csharp
context.Database.EnsureCreated();
```

Creates the database and its schema if they do not exist. It does not provide the migration history and incremental schema-update workflow.

**Migrations\:**

Migrations allow developers to track changes to their models and update the database schema over time.

For example\:

1. Initially, Student has `Id` and `Name`\.
2. Later, you add an `Email` property.
3. You create a migration.
4. EF Core generates the database schema changes.
5. You apply the migration to the database.

For our project, to use migrations instead of `EnsureCreated()`\:

1\. Remove this line from `Program.cs`\:

```csharp
context.Database.EnsureCreated();
```

2\. Create an initial migration\:

```bash
dotnet ef migrations add InitialCreate
```

3\. Apply it to the database\:

```bash
dotnet ef database update
```

The migration commands create and update the database schema based on your entity models.

Do not combine `EnsureCreated()` and migrations as competing schema-management approaches in the same database.

## 8\. Database First vs Code First

These are two common ways of working with EF Core.

| Code First | Database First |
|--------|--------|
| Begin with C\# entity classes | Begin with an existing database |
| Define models in code | Generate models from database structure |
| Use migrations to create/update schema | Scaffold entity classes and context |
| Suitable when application code drives database design | Useful when a database already exists |

**Code First example\:**

You create\:

```csharp
public class Student
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
}
```

Then use migrations to create the database schema.

**Database First example\:**

You already have a database containing a `Students` table. EF Core can scaffold C\# entity classes and a `DbContext` from that database.

---

## 9\. ADO.NET vs Entity Framework Core

This is an important comparison for examinations.

| ADO.NET | Entity Framework Core |
|--------|--------|
| Data access technology | ORM |
| Often requires manually written SQL | Can generate SQL automatically |
| Uses `SqlConnection`, `SqlCommand`, `SqlDataReader` | Uses entities, `DbContext`, `DbSet` |
| Manual object mapping is common | Automatic object-relational mapping |
| More direct control over SQL execution | Higher-level abstraction |
| Can be more verbose for common CRUD operations | Simplifies common CRUD operations |
| Suitable for direct database access and fine-grained control | Suitable for object-oriented data access and LINQ-based queries |

**Remember\:** EF Core is built on top of database-provider functionality. It does not replace the database or eliminate SQL; it makes database interaction easier at the application level.

## 10\. Examination-oriented notes

### Important definitions to memorize

1. **ORM\:** A technique that maps objects in an object-oriented programming language to relational database tables.
2. **Entity Framework Core\:** An open-source, cross-platform ORM for .NET applications.
3. **Entity\:** A class representing data that can be stored in a database.
4. **DbContext\:** A class that coordinates database operations and tracks changes to entities.
5. **DbSet\:** A collection representing entities of a particular type that EF Core can query and save.
6. **Database Provider\:** A component that enables EF Core to communicate with a particular database system.
7. **CRUD\:** Create, Read, Update, and Delete operations performed on database records.
8. **Migration\:** A mechanism for tracking and applying changes to a database schema.

### Important questions

(High priority) **Long-answer questions**

1. What is ORM? Why do we need ORM? Explain its advantages.
2. Explain Entity Framework Core and its important components.
3. Explain the role of Database Provider, Data Model, and DbContext in EF Core.
4. Explain CRUD operations in EF Core with suitable examples.

**Short-answer questions**

1. Define ORM.
2. What is Entity Framework Core?
3. What is DbContext?
4. What is DbSet?
5. What is a database provider?
6. Differentiate between Code First and Database First.
7. What is a migration?
8. Differentiate between ADO.NET and EF Core.

**Programming questions**

1. Create a Student model and configure an EF Core database context.
2. Write a program to insert and retrieve student records using EF Core.
3. Write a program to update and delete student records using EF Core.

### Practice questions

Try these before moving to the next topic.

**Quick knowledge check** (/4 answered)

## Unit 5 progress report

| Topic | Status |
|--------|--------|
| Database introduction | (Completed) |
| ADO.NET fundamentals | (Completed) |
| Connected and disconnected architecture | (Completed) |
| Connection, Command, DataReader | (Completed) |
| DataAdapter and DataSet | (Completed) |
| ORM | (Completed) |
| Entity Framework Core | (Completed) |
| Database provider, models, DbContext | (Completed) |
| CRUD operations | (Completed) |

**Programming covered\:** ADO.NET data retrieval, Books with price greater than 1000, EF Core Student model, DbContext, SQLite setup, and CRUD.

**Revise especially\:** `DbContext`, `DbSet`, `SaveChanges()`, ORM advantages, and ADO.NET vs EF Core.

The Unit 5 syllabus topics are now covered. fileciteturn10file0 The ORM question is explicitly present in the 2082 paper. fileciteturn12file1

**Next: Unit 6 - State Management on ASP.NET Core Applications.** We will cover why HTTP is stateless, Session, TempData, HttpContext, Cache, Cookies, Query Strings, and Hidden Fields, including the important two-page programming question from the 2082 paper.

## Response:
11/29/2026, 5:25:39 PM · gpt-6

> **Inspected Unit 6 source content and materialized files for analysis**
>
> 
>
> **Inspecting ZIP contents for Unit 6**
>
>
> **Inspected ZIP contents for Unit 6**
>
> 
>
> **Inspecting ZIP archive contents**
>
>
> **Inspected ZIP archive contents**
>
> 
>
> **Checking available files and directory path**
>
>
> **Checked available files and directory path**
>
> 
>
> **Inspecting ZIP archive contents**
>
>
> **Inspected ZIP contents and extracted and rendered PDF pages**
>
> 
>
> Worked for 4m 1s

# Unit 6: State Management on ASP.NET Core Applications

(New unit - 4 hours in syllabus) (High exam priority)

We are now starting Unit 6. This unit is particularly important because the 2082 examination asks about **Session State** and includes a programming question requiring two pages, P1 and P2, to pass a user's name using both a **Query String** and a **Hidden Field**\.

Our reference textbook covers this chapter on printed pages 316-325.

## 1\. What is state management?

Imagine you visit an online shopping website.

1. You log in.
2. You add a laptop to your cart.
3. You open another page.
4. You view your profile.

The website needs to remember information about you and your activities while you navigate between pages.

This is called **state management**\.

**Definition\:** State management is the process of maintaining and preserving user or application information across multiple HTTP requests.

Examples of information that an application may need to remember\:

- Username
- Shopping cart items
- Login information
- User preferences
- Temporary messages
- Selected products

## 2\. Why do we need state management?

To understand this, we must first understand an important characteristic of HTTP.

### HTTP is a stateless protocol

HTTP is a stateless protocol, which means that each HTTP request is independent. By default, the server does not automatically remember information from previous requests.

Consider this example\:

**Without state management**

1. **Request 1**
   
   Browser: My name is John.
   
   (Server processes request)
2. **Request 2**
   
   Browser: Show my profile.
   
   (Server does not automatically remember John)
3. **Result**
   
   The application needs a mechanism to retrieve or preserve John's information.

Each request is a separate communication between the browser and server.

For example\:

```text
Request 1: GET /home
Response 1: Home page

Request 2: GET /profile
Response 2: Profile page
```

The second request does not automatically contain all the information from the first request.

Therefore, ASP.NET Core provides different state-management techniques.

## 3\. State-management approaches

Your textbook identifies seven approaches\:

| Storage approach | Description |
|--------|--------|
| Cookies | HTTP cookies; may identify data stored by server-side application code |
| Session State | HTTP cookies and server-side application code |
| TempData | HTTP cookies or session state |
| Query Strings | HTTP query strings |
| Hidden Fields | HTTP form fields |
| HttpContext | Server-side application code |
| Cache | Server-side cache |

There are two broad categories\:

**A. Server-side strategies**

- Session State
- TempData
- HttpContext
- Cache

**B. Client-side strategies**

- Cookies
- Query Strings
- Hidden Fields

Let's study them in this order, following the textbook.

---

## 4\. Server-side strategy: Session State

### 4.1 What is Session State?

**Definition\:** Session State is an ASP.NET Core mechanism used to store user-specific data while a user browses an application.

It allows an application to preserve data across multiple HTTP requests from the same browser session.

For example, we can store\:

```text
Name = John
Age = 32
```

The user can navigate to another page, and the application can retrieve these values.

### 4.2 How does Session State work?

ASP.NET Core maintains session data on the server and gives the browser a session ID through a cookie.

The browser sends this cookie with subsequent requests. The application uses the session ID to retrieve the associated session data.

**Session State working mechanism**

**Browser**

Sends HTTP request

Session ID cookie

**ASP.NET Core application**

Reads session ID

**Server-side session storage**

Retrieves the user's stored data

Returns response containing requested information

**Browser receives response**

**Important\:** The browser normally stores the session identifier, not the actual session data. The session data is maintained by the server-side session store.

### 4.3 Important characteristics of Session State

According to the textbook\:

1. Session State is useful for user data specific to a particular session.
2. It does not provide permanent storage across sessions.
3. ASP.NET Core maintains session state using a cookie containing a session ID.
4. The browser sends this cookie with each request.
5. Session data can be deleted using `ISession.Clear()` or when the session expires.
6. Session has a limited lifetime after the last request. The textbook mentions a default timeout of 20 minutes.
7. Session state is not a replacement for permanent database storage.

**Advantages**

- Stores user-specific information.
- Preserves data across multiple requests.
- Data is stored on the server rather than directly in the browser.

**Disadvantages**

- Requires server-side storage.
- Session data expires.
- Distributed applications need shared or distributed session storage to share sessions across servers.

### 4.4 TEXTBOOK APPROACH: Implementing Session State

The reference textbook uses the older ASP.NET Core hosting model with `Startup.cs`\.

**Step 1: Configure Session in `Startup.cs`**

Inside `ConfigureServices()`\:

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddSession();

    services.AddControllersWithViews();
}
```

`AddSession()` registers the services required for session state.

**Step 2: Enable Session Middleware**

Inside `Configure()`\:

```csharp
public void Configure(IApplicationBuilder app)
{
    app.UseSession();

    app.UseMvc();
}
```

`UseSession()` enables session middleware.

The textbook emphasizes that `UseSession()` must be invoked before `UseMvc()`\.

**Step 3: Store and retrieve session data**

In the textbook's `WelcomeController`\:

```csharp
public class WelcomeController : Controller
{
    public IActionResult Index()
    {
        HttpContext.Session.SetString("Name", "John");

        HttpContext.Session.SetInt32("Age", 32);

        return View();
    }

    public IActionResult Get()
    {
        User newUser = new User()
        {
            Name = HttpContext.Session.GetString("Name"),

            Age = HttpContext.Session.GetInt32("Age").Value
        };

        return View(newUser);
    }
}
```

Understand the methods\:

| Method | Purpose |
|--------|--------|
| `SetString()` | Stores a string value |
| `GetString()` | Retrieves a string value |
| `SetInt32()` | Stores an integer value |
| `GetInt32()` | Retrieves an integer value |
| `Clear()` | Removes all session values |
| `Remove()` | Removes a particular session key |

For example\:

```csharp
HttpContext.Session.SetString("Name", "John");
```

Stores the name John under the key `Name`\.

```csharp
string? name = HttpContext.Session.GetString("Name");
```

Retrieves the stored name.

### 4.5 MODERN .NET IMPLEMENTATION

The concept is the same in modern ASP.NET Core, but the configuration is usually done in `Program.cs` instead of `Startup.cs`\.

**Step 1: Create an MVC project**

```bash
dotnet new mvc -n SessionDemo
cd SessionDemo
code .
```

**Step 2: Configure `Program.cs`**

Replace the relevant contents with\:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllersWithViews();

// Register a distributed in-memory cache
builder.Services.AddDistributedMemoryCache();

// Register Session services
builder.Services.AddSession(options =>
{
    options.IdleTimeout = TimeSpan.FromMinutes(20);

    options.Cookie.HttpOnly = true;

    options.Cookie.IsEssential = true;
});

var app = builder.Build();

if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Home/Error");
    app.UseHsts();
}

app.UseHttpsRedirection();

app.UseStaticFiles();

app.UseRouting();

// Session middleware
app.UseSession();

app.UseAuthorization();

app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");

app.Run();
```

**Why do we use `AddDistributedMemoryCache()`?**

The built-in session service needs an `IDistributedCache` implementation. This registers an in-memory implementation suitable for learning and a single application instance.

Despite its name, it is not a shared distributed cache across multiple servers.

**Why do we use `UseSession()`?**

It enables session handling for incoming requests. It must be placed after routing and before endpoints that need session access.

**Step 3: Create a User model**

Create `Models/User.cs`\:

```csharp
namespace SessionDemo.Models;

public class User
{
    public string Name { get; set; } = "";

    public int Age { get; set; }
}
```

**Step 4: Create a controller**

Create `Controllers/WelcomeController.cs`\:

```csharp
using Microsoft.AspNetCore.Mvc;
using SessionDemo.Models;

namespace SessionDemo.Controllers;

public class WelcomeController : Controller
{
    public IActionResult Index()
    {
        HttpContext.Session.SetString("Name", "John");

        HttpContext.Session.SetInt32("Age", 32);

        return Content("Session values saved!");
    }

    public IActionResult Get()
    {
        var newUser = new User
        {
            Name = HttpContext.Session.GetString("Name") ?? "Unknown",

            Age = HttpContext.Session.GetInt32("Age") ?? 0
        };

        return View(newUser);
    }
}
```

**Step 5: Create a view**

Create the folder `Views/Welcome/` if it doesn't exist.

Create `Views/Welcome/Get.cshtml`\:

```cshtml
@model SessionDemo.Models.User

<h1>Session Data</h1>

<p>Name: @Model.Name</p>

<p>Age: @Model.Age</p>
```

**Step 6: Run and test**

```bash
dotnet run
```

Open the localhost URL shown in your terminal and visit\:

```text
/Welcome/Index
```

This stores the session values.

Then visit\:

```text
/Welcome/Get
```

Expected output\:

```text
Session Data

Name: John
Age: 32
```

You can also test the second URL directly after visiting the first, using the same browser session.

### 4.6 Older vs Modern Session Configuration

| Older textbook approach | Modern .NET approach |
|--------|--------|
| `Startup.cs` | `Program.cs` |
| `ConfigureServices()` | `builder.Services` |
| `services.AddSession()` | `builder.Services.AddSession()` |
| `Configure()` | Middleware configured using `app` |
| `app.UseSession()` | `app.UseSession()` |

The main concept has not changed: register session services, enable session middleware, then use `HttpContext.Session` to store and retrieve values.

---

## 5\. Server-side strategy: TempData

### 5.1 What is TempData?

**Definition\:** TempData is an ASP.NET Core mechanism used to store data temporarily so that it can be accessed by another request, typically after a redirect.

For example, imagine a user submits a registration form.

The application saves the user and redirects to another page. We want to display\:

```text
Registration successful!
```

TempData is useful for passing this temporary message from one request to another.

### 5.2 Important characteristics

1. TempData stores data temporarily.
2. It can pass data between controller actions and views.
3. It is commonly used after redirection.
4. Data is normally removed after it is read.
5. `Keep()` and `Peek()` allow data to be retained.
6. TempData providers can use cookies or session state.

### 5.3 Important methods

| Method | Purpose |
|--------|--------|
| `TempData["key"]` | Stores or reads a value |
| `TempData.Keep()` | Retains TempData for another request |
| `TempData.Keep("key")` | Retains a particular key |
| `TempData.Peek("key")` | Reads a value without marking it for deletion |

### 5.4 TEXTBOOK APPROACH: TempData example

The textbook demonstrates three controller actions\:

```csharp
public class TempDataController : Controller
{
    public IActionResult First()
    {
        TempData["UserId"] = 101;

        return View();
    }

    public IActionResult Second()
    {
        var userId = TempData["UserId"] ?? null;

        return View();
    }

    public IActionResult Third()
    {
        var userId = TempData["UserId"] ?? null;

        return View();
    }
}
```

The important behavior is\:

- `First()` stores `UserId`\.
- `Second()` reads `UserId`\.
- Normally, reading it marks it for deletion.
- `Third()` therefore cannot normally read it again.

To preserve it, use\:

```csharp
TempData.Keep("UserId");
```

Or read it without marking it for deletion\:

```csharp
var userId = TempData.Peek("UserId");
```

### 5.5 MODERN .NET IMPLEMENTATION

The controller syntax remains essentially the same in modern ASP.NET Core MVC.

For example\:

```csharp
using Microsoft.AspNetCore.Mvc;

public class MessageController : Controller
{
    public IActionResult First()
    {
        TempData["Message"] = "Registration successful!";

        return RedirectToAction("Second");
    }

    public IActionResult Second()
    {
        return View();
    }
}
```

Create `Views/Message/Second.cshtml`\:

```cshtml
<h1>Registration Result</h1>

<p>@TempData["Message"]</p>
```

When the user visits `/Message/First`, the application stores the message and redirects to `/Message/Second`\.

The second action's view displays the message.

**Remember the difference\:**

- Session is designed for data associated with a user's session.
- TempData is designed for temporary data that needs to survive a request transition, especially a redirect.

---

## 6\. Server-side strategy: HttpContext

### 6.1 What is HttpContext?

**Definition\:** `HttpContext` is an object that contains information about the current HTTP request and response.

Whenever ASP.NET Core processes an HTTP request, it provides an `HttpContext` representing that request.

It gives access to important information such as\:

- Request
- Response
- Session
- User
- Cookies
- Request headers
- Query strings
- Connection information

For example\:

```csharp
public IActionResult Index()
{
    string path = HttpContext.Request.Path;

    string method = HttpContext.Request.Method;

    return Content($"Path: {path}, Method: {method}");
}
```

If the user visits `/Home/Index`, the output will be similar to\:

```text
Path: /Home/Index, Method: GET
```

### 6.2 Important properties of HttpContext

| Property | Purpose |
|--------|--------|
| `Request` | Contains incoming HTTP request information |
| `Response` | Represents the outgoing HTTP response |
| `Session` | Accesses session data |
| `User` | Contains information about the current authenticated principal |
| `RequestServices` | Provides access to request-scoped services |
| `Connection` | Contains connection information |
| `Items` | Stores data for the current request |

### 6.3 HttpContext.Items example

`Items` is useful when we want to share information between middleware and other components during the same HTTP request.

```csharp
public IActionResult Index()
{
    HttpContext.Items["Message"] = "Hello from HttpContext";

    var message = HttpContext.Items["Message"]?.ToString();

    return Content(message ?? "");
}
```

**Important\:** `HttpContext` is not a permanent storage mechanism. Its request-specific information is associated with the current HTTP request and is not automatically preserved for the next request.

### 6.4 The textbook's request-processing-time example

The reference textbook uses `HttpContext.Current.Items` to store the beginning time of a request and calculate the processing duration at the end.

That is an older ASP.NET approach. In modern ASP.NET Core, we can implement the same idea using middleware\:

```csharp
app.Use(async (context, next) =>
{
    var start = DateTime.UtcNow;

    await next();

    var duration = DateTime.UtcNow - start;

    Console.WriteLine(
        $"Request processing time: {duration.TotalMilliseconds} ms");
});
```

Here\:

- `context` represents the current HTTP request.
- `next()` passes processing to the next middleware.
- After the next middleware completes, we calculate elapsed time.

**Older vs modern\:** ASP.NET Core does not use the old static `HttpContext.Current` pattern. Use the current request's `HttpContext` or inject `IHttpContextAccessor` when access is required outside a controller or middleware.

---

## 7\. Server-side strategy: Cache

### 7.1 What is caching?

**Definition\:** Caching is the technique of temporarily storing frequently used data so that it can be retrieved faster when needed again.

Imagine your website repeatedly retrieves a list of categories from a database.

Without caching\:

```text
Request 1 → Database query
Request 2 → Database query
Request 3 → Database query
Request 4 → Database query
```

The same data is retrieved repeatedly.

With caching\:

```text
Request 1 → Database query → Store in cache

Request 2 → Retrieve from cache

Request 3 → Retrieve from cache

Request 4 → Retrieve from cache
```

This can reduce database workload and improve performance.

### 7.2 Types of cache in ASP.NET Core

| Type | Description |
|--------|--------|
| In-memory cache | Stores data in the application's server memory |
| Distributed cache | Stores data in an external or shared cache system, such as Redis |
| Response caching | Caches HTTP responses according to caching rules |

### 7.3 Modern .NET example: In-memory cache

In a modern MVC application, register the cache service in `Program.cs`\:

```csharp
builder.Services.AddMemoryCache();
```

Then inject `IMemoryCache` into a controller\:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Caching.Memory;

public class CacheController : Controller
{
    private readonly IMemoryCache _cache;

    public CacheController(IMemoryCache cache)
    {
        _cache = cache;
    }

    public IActionResult Index()
    {
        string message = _cache.GetOrCreate(
            "welcome-message",
            entry =>
            {
                entry.AbsoluteExpirationRelativeToNow =
                    TimeSpan.FromMinutes(5);

                return "Hello from cache!";
            })!;

        return Content(message);
    }
}
```

Explanation\:

- `AddMemoryCache()` registers the in-memory cache service.
- `IMemoryCache` is the interface used to access the cache.
- `_cache.GetOrCreate()` retrieves an existing value or creates and stores it.
- `AbsoluteExpirationRelativeToNow` sets the cache expiration time.

**Important distinction\:** Session stores user-specific session data. Cache stores data to improve performance and is not automatically private to one user. Do not store sensitive user-specific data in a shared cache without proper key design and access controls.

---

# 8\. Client-side strategies

Client-side strategies store or transmit information through the user's browser.

The textbook covers\:

1. Cookies
2. Query Strings
3. Hidden Fields

## 8.1 Cookies

### What are cookies?

**Definition\:** Cookies are small pieces of data stored in the user's browser by a website.

The browser sends applicable cookies with subsequent requests to that website.

Example\:

```text
User visits website
       ↓
Server sends a cookie
       ↓
Browser stores cookie
       ↓
Browser sends cookie with later requests
       ↓
Server reads cookie
```

Cookies can be used for\:

- Remembering user preferences.
- Maintaining session identifiers.
- Personalizing website content.
- Remembering non-sensitive settings.

### Reading a cookie

The textbook shows reading cookies through `HttpContextAccessor` or the `Request` object.

Modern ASP.NET Core controller example\:

```csharp
public IActionResult ReadCookie()
{
    string? value = Request.Cookies["Theme"];

    return Content(value ?? "No cookie found");
}
```

### Writing a cookie

```csharp
public IActionResult WriteCookie()
{
    CookieOptions options = new CookieOptions
    {
        Expires = DateTimeOffset.UtcNow.AddDays(7),

        HttpOnly = true,

        Secure = true,

        SameSite = SameSiteMode.Lax
    };

    Response.Cookies.Append("Theme", "Dark", options);

    return Content("Cookie created");
}
```

### Removing a cookie

```csharp
public IActionResult RemoveCookie()
{
    Response.Cookies.Delete("Theme");

    return Content("Cookie deleted");
}
```

### Important cookie properties

| Property | Purpose |
|--------|--------|
| `Expires` | Specifies the cookie expiration date |
| `HttpOnly` | Prevents JavaScript from reading the cookie |
| `Secure` | Sends the cookie only over HTTPS |
| `SameSite` | Controls cross-site cookie sending behavior |

**Advantages**

- Stores information in the browser.
- Can persist between visits if expiration is configured.
- Useful for preferences and identification.

**Disadvantages**

- Users can delete or modify cookies.
- Browsers impose size and quantity limits.
- Cookies are sent with requests, creating additional overhead.
- Sensitive data should not be stored in plain-text cookies.

---

## 8.2 Query Strings

### What is a Query String?

**Definition\:** A query string is a part of a URL that passes data to the server using key-value pairs.

Example\:

```text
https://example.com/Welcome/Get?name=John&age=31
```

Here\:

- `name=John` is one parameter.
- `age=31` is another parameter.
- `&` separates the parameters.
- `?` begins the query string.

### How does it work?

The browser sends the values as part of the URL. ASP.NET Core can bind these values to action method parameters.

### TEXTBOOK APPROACH

The reference textbook demonstrates\:

```csharp
public IActionResult GetQueryString(string name, int age)
{
    User newUser = new User()
    {
        Name = name,
        Age = age
    };

    return View(newUser);
}
```

Visit\:

```text
/Welcome/GetQueryString?name=John&age=31
```

ASP.NET Core model binding automatically maps the query string values to the action parameters.

### MODERN .NET IMPLEMENTATION

The same action method works in modern ASP.NET Core MVC\:

```csharp
using Microsoft.AspNetCore.Mvc;

public class WelcomeController : Controller
{
    public IActionResult GetQueryString(string name, int age)
    {
        return Content($"Name: {name}, Age: {age}");
    }
}
```

Test in your browser\:

```text
/Welcome/GetQueryString?name=John&age=31
```

Expected output\:

```text
Name: John, Age: 31
```

### Advantages

- Simple to implement.
- Easy to share URLs containing non-sensitive parameters.
- Supports bookmarking.
- Useful for filtering, searching, and pagination.

### Disadvantages

- Data is visible in the URL.
- URL length is limited by browser and server constraints.
- Values may appear in browser history, logs, and shared links.
- Should not be used for passwords or sensitive information.

## 8.3 Hidden Fields

### What are Hidden Fields?

**Definition\:** Hidden fields are HTML form elements used to store data on a web page without displaying that data to the user.

They allow data to be submitted to the server along with a form.

HTML syntax\:

```html
<input type="hidden" name="userId" value="101">
```

The user does not see this field on the page, but its value is submitted when the form is submitted.

### How does it work?

1. The server generates a page containing a hidden field.
2. The browser receives the HTML.
3. The user submits the form.
4. The hidden field value is included in the HTTP request.
5. The server retrieves the value.

Example\:

```html
<form method="post">
    <input type="hidden" name="userId" value="101">

    <button type="submit">Submit</button>
</form>
```

The server can receive the value using model binding\:

```csharp
[HttpPost]
public IActionResult Submit(int userId)
{
    return Content($"User ID: {userId}");
}
```

### Advantages

- Does not display data on the page.
- Easy to use with HTML forms.
- Useful for passing values between form submissions.

### Disadvantages

- The data is stored on the client side.
- Users can inspect and modify hidden field values.
- It should not be trusted without server-side validation.

**Important\:** Hidden does not mean secure. A hidden field is not encrypted or protected from modification just because it is invisible on the page.

---

# 9\. Important 2082 examination programming question

(Very important - directly asked in 2082)

**Question\:**

Write a program to create two pages P1 and P2. P1 collects the user's name and has two buttons to navigate to P2\:

1. One using Query String.
2. Another using Hidden Field.

P2 should display the name, showing both methods of retrieval.

Let's implement it in modern ASP.NET Core MVC.

## Step 1: Create the project

```bash
dotnet new mvc -n StateManagementDemo
cd StateManagementDemo
code .
```

## Step 2: Project structure

We will create these files\:

```text
StateManagementDemo/
│
├── Controllers/
│   └── HomeController.cs
│
├── Views/
│   └── Home/
│       ├── P1.cshtml
│       └── P2.cshtml
│
└── Program.cs
```

The default MVC project already contains most of the required configuration.

## Step 3: Create the controller

Replace `Controllers/HomeController.cs` with\:

```csharp
using Microsoft.AspNetCore.Mvc;

namespace StateManagementDemo.Controllers;

public class HomeController : Controller
{
    // Page P1
    [HttpGet]
    public IActionResult P1()
    {
        return View();
    }

    // P2 receives name through Query String
    [HttpGet]
    public IActionResult P2Query(string name)
    {
        ViewBag.Name = name;

        ViewBag.Method = "Query String";

        return View("P2");
    }

    // P2 receives name through Hidden Field
    [HttpPost]
    public IActionResult P2Hidden(string name)
    {
        ViewBag.Name = name;

        ViewBag.Method = "Hidden Field";

        return View("P2");
    }
}
```

### Understand the controller

**P1 action\:**

```csharp
public IActionResult P1()
{
    return View();
}
```

Displays the first page.

**P2Query action\:**

```csharp
public IActionResult P2Query(string name)
```

Receives the `name` parameter from the query string.

For example\:

```text
/Home/P2Query?name=John
```

**P2Hidden action\:**

```csharp
public IActionResult P2Hidden(string name)
```

Receives the name from the submitted hidden form field through model binding.

## Step 4: Create Page P1

Create `Views/Home/P1.cshtml`\:

```cshtml
@{
    ViewData["Title"] = "Page P1";
}

<h1>Page P1</h1>

<label for="name">Enter your name:</label>

<input type="text" id="name" />

<br />
<br />

<!-- Button 1: Query String -->
<button type="button" onclick="goUsingQueryString()">
    Go to P2 using Query String
</button>

<br />
<br />

<!-- Button 2: Hidden Field -->
<form asp-controller="Home"
      asp-action="P2Hidden"
      method="post"
      onsubmit="return prepareHiddenField()">

    <input type="hidden" name="name" id="hiddenName" />

    <button type="submit">
        Go to P2 using Hidden Field
    </button>

</form>

<script>
    function goUsingQueryString() {

        const name = document.getElementById("name").value;

        window.location.href =
            "/Home/P2Query?name=" + encodeURIComponent(name);
    }

    function prepareHiddenField() {

        const name = document.getElementById("name").value;

        document.getElementById("hiddenName").value = name;

        return true;
    }
</script>
```

### Understand the two buttons

**Button 1: Query String**

```javascript
window.location.href =
    "/Home/P2Query?name=" + encodeURIComponent(name);
```

This navigates to P2 and attaches the name to the URL.

For John\:

```text
/Home/P2Query?name=John
```

**Button 2: Hidden Field**

```html
<input type="hidden" name="name" id="hiddenName">
```

This creates a hidden input field.

The JavaScript function\:

```javascript
document.getElementById("hiddenName").value = name;
```

copies the user's entered name into that hidden field before the form is submitted.

The form submits using HTTP POST, so the name is sent in the request body rather than appearing in the URL.

## Step 5: Create Page P2

Create `Views/Home/P2.cshtml`\:

```cshtml
@{
    ViewData["Title"] = "Page P2";
}

<h1>Page P2</h1>

<p>Name: @ViewBag.Name</p>

<p>Data received using: @ViewBag.Method</p>

<a asp-controller="Home" asp-action="P1">
    Back to P1
</a>
```

Razor automatically HTML-encodes ordinary output such as `@ViewBag.Name`\.

## Step 6: Run the application

```bash
dotnet run
```

Open the localhost URL displayed in your terminal, followed by\:

```text
/Home/P1
```

Enter\:

```text
John
```

Now test both buttons.

**Method 1 - Query String**

(HTTP GET)

Example URL

`https://localhost:xxxx/Home/P2Query?name=John`

P2 displays: John

---

**Method 2 - Hidden Field**

(HTTP POST)

Example request body

`name=John`

P2 displays: John

### Comparison: Query String vs Hidden Field

| Query String | Hidden Field |
|--------|--------|
| Data is passed through URL | Data is passed through an HTML form |
| Usually uses GET | Commonly uses POST |
| Values are visible in URL | Values are not displayed on the page |
| Can be bookmarked and shared | Not directly shareable as a URL |
| Data can be modified | Data can also be modified |
| Not suitable for sensitive data | Also not suitable for sensitive data |

**Exam tip\:** If asked to compare these two methods, mention where the data is transmitted: URL for Query String and form submission for Hidden Field.

**Security note\:** In a real application, protect POST forms against Cross-Site Request Forgery (CSRF). ASP.NET Core MVC Form Tag Helper generates an antiforgery token, and you can validate it using `[ValidateAntiForgeryToken]` on the POST action.

---

# 10\. Important examination notes

### Definitions to memorize

1. **State Management\:** Maintaining user or application information across multiple HTTP requests.
2. **Stateless HTTP\:** A protocol in which each request is independent and previous request information is not automatically retained.
3. **Session State\:** A mechanism for storing user-specific information across requests during a session.
4. **TempData\:** A mechanism for temporarily passing data between requests, especially after redirection.
5. **HttpContext\:** An object containing information about the current HTTP request and response.
6. **Caching\:** Temporarily storing frequently used data to improve application performance.
7. **Cookie\:** A small piece of data stored in the user's browser.
8. **Query String\:** A mechanism for passing key-value parameters through a URL.
9. **Hidden Field\:** An HTML form element that stores data without displaying it on the page.

### Important questions

(Very high priority)

**Long/short-answer questions**

1. Explain state management in ASP.NET Core and why it is needed.
2. What is Session State? Explain its working mechanism.
3. Explain TempData and its `Keep()` and `Peek()` methods.
4. Explain HttpContext and its important properties.
5. What is caching? Explain its importance.
6. Explain Cookies, Query Strings, and Hidden Fields.
7. Differentiate between Session State and TempData.
8. Differentiate between Query Strings and Hidden Fields.

**Programming questions**

1. Write a program to store and retrieve user information using Session State.
2. Demonstrate passing data between controller actions using TempData.
3. Write a program to read, write, and delete cookies.
4. Create two pages to pass a user's name using Query String and Hidden Field.

The last question is directly based on the 2082 examination paper.

## 11\. Quick revision checklist

| Topic | Status |
|--------|--------|
| Stateless HTTP | (Completed) |
| State-management approaches | (Completed) |
| Session State | (Completed) |
| TempData | (Completed) |
| HttpContext | (Completed) |
| Cache | (Completed) |
| Cookies | (Completed) |
| Query Strings | (Completed) |
| Hidden Fields | (Completed) |
| P1 and P2 programming question | (Completed) |

**Remember these important differences\:**

- Session = user-specific data across requests.
- TempData = temporary data, usually across a redirect.
- HttpContext = information about the current request and response.
- Cache = temporary storage for faster data access.
- Cookie = browser-side storage.
- Query String = data in the URL.
- Hidden Field = data submitted through an HTML form.

## Unit 6 progress

All topics listed in your syllabus have now been covered. The practical P1/P2 question is also implemented using modern ASP.NET Core MVC.

**Next: Unit 7 - Client-side Development in ASP.NET Core.**

We will cover client-side technologies, jQuery, form validation, SPA architecture, Angular, and React. jQuery validation is particularly important because it appeared in the 2082 paper.

## Response:
11/29/2026, 7:48:49 PM · gpt-6

> **Inspecting Unit 7 source materials**
>
>
> **Inspected Unit 7 source materials**
>
> 
>
> **Rendering PDF pages into a contact sheet**
>
>
> **Rendered PDF pages into a contact sheet**
>
> 
>
> **Extracting and Inspecting ASP.NET Core PDF**
>
>
> **Rendering contact sheets for scanned pages**
>
>
> **Inspected and analyzed scanned ASP.NET Core PDF pages**
>
> 
>
> Worked for 4m 41s

# Unit 7 - Client-Side Development in ASP.NET Core

This unit is about the technologies that run in the user's browser and make web pages interactive.

We'll cover four main areas\:

1. **Client-side web technologies** - HTML, CSS, JavaScript and how they work with ASP.NET Core.
2. **jQuery** - selectors, events and DOM manipulation.
3. **Forms and validation** - especially jQuery client-side validation, an important question in the 2082 paper.
4. **SPA frameworks** - Single Page Applications, Angular and React.

A key concept throughout this unit: **client-side validation improves the user experience, but server-side validation is still necessary for security.**

## 1\. Common client-side web technologies

A web application usually has two sides\:

- **Client side (frontend)\:** Runs in the user's browser. It displays the page and responds to user actions.
- **Server side (backend)\:** Runs on the web server. It handles business logic, database operations, authentication and other processing.

For example, in an online shopping application\:

1. The browser displays products.
2. JavaScript updates the shopping cart when the user clicks **Add to Cart**\.
3. The browser sends a request to the ASP.NET Core server.
4. The server checks the product and saves the cart information.
5. The server sends a response to the browser.

**Common client-side technologies**

| Technology | Main purpose |
|--------|--------|
| HTML | Defines page structure and content |
| CSS | Controls appearance and layout |
| JavaScript | Adds behavior and interactivity |
| jQuery | Simplifies JavaScript operations |
| Angular | Framework for building frontend applications |
| React | JavaScript library for building user interfaces |
| Vue | Progressive JavaScript framework for user interfaces |

ASP.NET Core can generate HTML on the server using Razor, while JavaScript and related technologies make that HTML interactive in the browser.

## 2\. JavaScript fundamentals

JavaScript is a programming language commonly used to make web pages interactive. It runs in the browser and can also run outside the browser using environments such as Node.js.

### What can JavaScript do?

- Read and change HTML elements.
- Change CSS styles.
- Respond to mouse and keyboard events.
- Validate form input.
- Send requests to a server.
- Receive and process data from APIs.
- Update parts of a web page without reloading the whole page.

### Adding JavaScript to HTML

There are three common ways.

**A. Inline JavaScript**

```html
<button onclick="alert('Hello!')">Click Me</button>
```

The JavaScript is written directly in an HTML attribute.

**B. Internal JavaScript**

```html
<!DOCTYPE html>
<html>
<body>
    <button onclick="showMessage()">Click Me</button>

    <script>
        function showMessage() {
            alert("Hello from JavaScript!");
        }
    </script>
</body>
</html>
```

**C. External JavaScript**

HTML file\:

```html
<script src="script.js"></script>
```

`script.js`\:

```javascript
function showMessage() {
    alert("Hello from an external file!");
}
```

External JavaScript is generally preferred for larger applications because it separates behavior from HTML.

### JavaScript variables and data

```javascript
let name = "Ram";
let age = 22;
let price = 1500.50;
let isStudent = true;

document.write(name);
document.write(age);
```

Common data types include\:

- String
- Number
- Boolean
- Undefined
- Null
- Object

Use `let` for variables that may change and `const` for values that should not be reassigned.

### JavaScript functions

A function is a reusable block of code that performs a task.

```javascript
function add(a, b) {
    return a + b;
}

let result = add(10, 20);
document.write(result);
```

Here, `a` and `b` are parameters, and `return` sends the result back to the caller.

### JavaScript events

An event is an action or occurrence that JavaScript can respond to.

Examples\:

- `click` - user clicks an element.
- `mouseover` - mouse moves over an element.
- `mouseout` - mouse leaves an element.
- `keydown` - user presses a key.
- `change` - a form control's value changes.
- `submit` - a form is submitted.
- `load` - a page or resource finishes loading.

Example\:

```html
<button onclick="showMessage()">Click</button>

<script>
    function showMessage() {
        alert("Button clicked!");
    }
</script>
```

### The DOM - Document Object Model

The DOM is a programming representation of an HTML document. It represents the page as a tree of objects, allowing JavaScript to access and modify HTML elements.

**Simplified DOM tree**

**Document**

**html**

**head**

title

**body**

h1, p, button

Example\:

```html
<p id="demo">Hello World</p>

<script>
    document.getElementById("demo").innerHTML =
        "Welcome to ASP.NET Core!";
</script>
```

Explanation\:

- `document` represents the HTML document.
- `getElementById("demo")` finds the element with ID `demo`\.
- `innerHTML` reads or changes the HTML content inside that element.

Other useful DOM methods and properties\:

| Method / property | Purpose |
|--------|--------|
| `getElementById()` | Finds an element by ID |
| `getElementsByTagName()` | Finds elements by tag name |
| `getElementsByClassName()` | Finds elements by class |
| `querySelector()` | Finds the first matching CSS selector |
| `querySelectorAll()` | Finds all matching CSS selectors |
| `innerHTML` | Gets or sets HTML content |
| `innerText` | Gets or sets visible text |
| `value` | Gets or sets a form control's value |
| `style` | Reads or changes inline CSS |

## 3\. Form validation

Form validation means checking whether the data entered by a user is correct and complete before processing it.

For example, a registration form may require\:

- Name must not be empty.
- Email must have a valid format.
- Password must meet minimum length requirements.
- Age must be within an acceptable range.

### Client-side vs server-side validation

| Client-side validation | Server-side validation |
|--------|--------|
| Runs in the browser | Runs on the server |
| Usually uses JavaScript | Uses backend code such as C\# |
| Gives quick feedback | Checks data before server processing |
| Can be bypassed | Cannot be safely replaced by browser checks |
| Improves user experience | Essential for security and data integrity |

**Important\:** Never trust client-side validation alone. A user can disable JavaScript or send a request directly without using your form. Always validate data on the server too.

### A simple JavaScript validation example

```html
<!DOCTYPE html>
<html>
<body>

<h2>Registration Form</h2>

<form onsubmit="return validateForm()">
    <label>Name:</label>
    <input type="text" id="name">

    <br><br>

    <label>Email:</label>
    <input type="text" id="email">

    <br><br>

    <button type="submit">Register</button>
</form>

<script>
function validateForm() {
    let name = document.getElementById("name").value;
    let email = document.getElementById("email").value;

    if (name.trim() === "") {
        alert("Name is required!");
        return false;
    }

    if (!email.includes("@")) {
        alert("Enter a valid email!");
        return false;
    }

    return true;
}
</script>

</body>
</html>
```

**How it works\:**

1. The user clicks Register.
2. The form's `onsubmit` event calls `validateForm()`\.
3. The function reads the values from the input elements.
4. If a condition fails, it displays an error and returns `false`\.
5. Returning `false` prevents normal form submission.
6. If all checks pass, it returns `true`, allowing submission.

This is a basic demonstration. Real email validation should use a proper validation rule rather than checking only for `@`\.

## 4\. jQuery

jQuery is a small, feature-rich JavaScript library designed to simplify common JavaScript tasks.

The textbook introduces jQuery as a library that simplifies\:

- HTML element selection.
- DOM manipulation.
- CSS manipulation.
- Event handling.
- Animation effects.
- AJAX operations (sending and receiving data asynchronously).

### Why use jQuery?

Without jQuery, developers often write more JavaScript to select elements, handle events and manipulate the DOM. jQuery provides shorter methods for many of these tasks.

For example, using normal JavaScript\:

```javascript
document.getElementById("demo").innerHTML = "Hello";
```

Using jQuery\:

```javascript
$("#demo").text("Hello");
```

Both change the text displayed in the element.

### Adding jQuery to a web page

The textbook uses a jQuery CDN reference. A CDN (Content Delivery Network) serves a library from an external server.

```html
<script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>
```

Place the script reference before the script that uses jQuery.

### jQuery syntax

The general syntax is\:

```javascript
$(selector).action();
```

- `$` identifies the jQuery function.
- `selector` identifies the HTML element(s).
- `action()` performs an operation on the selected element(s).

Example\:

```javascript
$("#demo").hide();
```

This selects the element with ID `demo` and hides it.

### jQuery selectors

Selectors identify HTML elements. They are similar to CSS selectors.

| Selector | Meaning |
|--------|--------|
| `$("p")` | Selects all paragraph elements |
| `$("#demo")` | Selects the element with ID `demo` |
| `$(".test")` | Selects all elements with class `test` |
| `$("*")` | Selects all elements |
| `$("p:first")` | Selects the first paragraph |
| `$("p.intro")` | Selects paragraphs with class `intro` |
| `$("[href]")` | Selects elements having an `href` attribute |
| `$("tr:even")` | Selects even-indexed table rows |
| `$("tr:odd")` | Selects odd-indexed table rows |

Example\:

```html
<p>This is paragraph one.</p>
<p>This is paragraph two.</p>
<p id="demo">This is paragraph three.</p>

<script>
    $("p").hide();
    $("#demo").show();
</script>
```

The first statement hides all paragraphs, and the second shows the paragraph with ID `demo`\.

### The document ready event

The document ready event ensures that the HTML document has been loaded and its DOM is ready before jQuery code executes.

Textbook-style syntax\:

```javascript
$(document).ready(function () {
    // jQuery code here
});
```

Shorter equivalent\:

```javascript
$(function () {
    // jQuery code here
});
```

Example\:

```html
<p>This is a paragraph.</p>
<button id="hideBtn">Hide</button>

<script>
$(document).ready(function () {
    $("#hideBtn").click(function () {
        $("p").hide();
    });
});
</script>
```

When the button is clicked, the paragraph is hidden.

### jQuery events

Events allow a web page to respond to user actions.

| Method | Purpose |
|--------|--------|
| `click()` | Runs code when an element is clicked |
| `dblclick()` | Runs code when an element is double-clicked |
| `mouseenter()` | Runs code when the mouse enters an element |
| `mouseleave()` | Runs code when the mouse leaves an element |
| `hover()` | Handles mouse enter and leave |
| `keydown()` | Runs code when a key is pressed |
| `keyup()` | Runs code when a key is released |
| `change()` | Runs code when a form value changes |
| `submit()` | Handles form submission |
| `focus()` | Runs code when an element receives focus |
| `blur()` | Runs code when an element loses focus |

Example\:

```javascript
$(document).ready(function () {

    $("#myButton").click(function () {
        alert("Button clicked!");
    });

    $("#myInput").focus(function () {
        $(this).css("background-color", "yellow");
    });

});
```

Here, `$(this)` refers to the element that triggered the event.

### jQuery DOM manipulation

DOM manipulation means changing the content or structure of an HTML document.

**Changing content**

```javascript
$("#demo").text("Hello World");
```

Sets plain text.

```javascript
$("#demo").html("<b>Hello World</b>");
```

Sets HTML content.

**Getting and setting input values**

```javascript
let name = $("#name").val();
```

Reads an input value.

```javascript
$("#name").val("Ram");
```

Sets an input value.

**Adding and removing HTML elements**

```javascript
$("#demo").append("<p>New paragraph</p>");
$("#demo").prepend("<p>First paragraph</p>");
```

- `append()` adds content at the end.
- `prepend()` adds content at the beginning.

Other methods include\:

- `after()` - inserts content after an element.
- `before()` - inserts content before an element.
- `remove()` - removes the selected element.
- `empty()` - removes its child content.

### jQuery CSS manipulation

jQuery can change CSS styles and classes.

```javascript
$("#demo").css("color", "blue");
```

Changes the text color.

```javascript
$("#demo").addClass("highlight");
$("#demo").removeClass("highlight");
$("#demo").toggleClass("highlight");
```

These methods add, remove or toggle a CSS class.

Example\:

```html
<style>
    .highlight {
        color: red;
        font-weight: bold;
    }
</style>

<p id="demo">Hello World</p>
<button id="changeBtn">Change Style</button>

<script>
$(document).ready(function () {
    $("#changeBtn").click(function () {
        $("#demo").addClass("highlight");
    });
});
</script>
```

### jQuery effects

The textbook also introduces effects that show, hide or animate elements.

| Method | Purpose |
|--------|--------|
| `hide()` | Hides an element |
| `show()` | Displays an element |
| `toggle()` | Switches between show and hide |
| `fadeIn()` | Fades an element in |
| `fadeOut()` | Fades an element out |
| `fadeToggle()` | Toggles fading |
| `slideDown()` | Slides an element down |
| `slideUp()` | Slides an element up |
| `slideToggle()` | Toggles sliding |
| `animate()` | Performs custom animation |

Example\:

```javascript
$("#demo").fadeOut(1000);
```

The selected element fades out over approximately one second.

### jQuery form validation - important exam topic

Let's build a simple form validation example using jQuery.

```html
<!DOCTYPE html>
<html>
<head>
    <title>jQuery Form Validation</title>

    <script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>
</head>
<body>

<h2>Registration Form</h2>

<form id="registerForm">

    <label>Name:</label>
    <input type="text" id="name">
    <span id="nameError"></span>

    <br><br>

    <label>Email:</label>
    <input type="text" id="email">
    <span id="emailError"></span>

    <br><br>

    <button type="submit">Register</button>

</form>

<script>
$(document).ready(function () {

    $("#registerForm").submit(function (event) {

        let valid = true;

        let name = $("#name").val().trim();
        let email = $("#email").val().trim();

        $("#nameError").text("");
        $("#emailError").text("");

        if (name === "") {
            $("#nameError").text("Name is required");
            valid = false;
        }

        if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
            $("#emailError").text("Enter a valid email");
            valid = false;
        }

        if (!valid) {
            event.preventDefault();
        }

    });

});
</script>

</body>
</html>
```

**Understand the important lines\:**

| Code | Meaning |
|--------|--------|
| `$(document).ready()` | Waits until the DOM is ready |
| `$("#registerForm")` | Selects the form |
| `.submit()` | Handles form submission |
| `event.preventDefault()` | Stops the browser's normal form submission |
| `$("#name").val()` | Reads the name input |
| `.trim()` | Removes whitespace from both ends |
| `.text()` | Displays an error message as text |
| `valid = false` | Indicates that validation failed |

**What happens when the user submits the form?**

1. jQuery catches the form submission.
2. It reads the name and email.
3. It checks the input values.
4. It displays error messages if the data is invalid.
5. It prevents submission if any validation fails.

This example uses custom jQuery validation. It is not the same thing as the jQuery Validation plugin.

### jQuery Validation and ASP.NET Core MVC

There are two related concepts to understand\:

1. **jQuery Validation plugin\:** Provides validation rules and methods for HTML forms.
2. **jQuery Unobtrusive Validation\:** Connects ASP.NET Core's validation metadata to jQuery Validation, allowing validation rules to be generated from model attributes.

For example, in an ASP.NET Core MVC model\:

```csharp
using System.ComponentModel.DataAnnotations;

public class Student
{
    [Required]
    public string Name { get; set; } = "";

    [Required]
    [EmailAddress]
    public string Email { get; set; } = "";
}
```

In the Razor view\:

```cshtml
@model Student

<form asp-action="Register" method="post">

    <label asp-for="Name"></label>
    <input asp-for="Name" />
    <span asp-validation-for="Name"></span>

    <label asp-for="Email"></label>
    <input asp-for="Email" />
    <span asp-validation-for="Email"></span>

    <button type="submit">Register</button>

</form>

@section Scripts {
    <partial name="_ValidationScriptsPartial" />
}
```

The standard MVC template provides `_ValidationScriptsPartial.cshtml`, which references the necessary jQuery validation scripts.

The controller must still validate the model\:

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public IActionResult Register(Student student)
{
    if (!ModelState.IsValid)
    {
        return View(student);
    }

    return Content("Registration successful!");
}
```

**Important distinction\:** Data Annotations define validation rules. jQuery Unobtrusive Validation can use those rules in the browser. `ModelState.IsValid` checks validation on the server.

**Exam takeaway**

If asked to explain jQuery form validation, describe how jQuery selects form elements, reads their values, checks the input, displays errors and prevents invalid submission. Also mention that server-side validation is still required.

## 5\. SPA - Single Page Application

A Single Page Application (SPA) is a web application that loads a single HTML page initially and then updates parts of the page dynamically as the user interacts with it.

In a traditional website, navigating to another page commonly causes the browser to request a new HTML document from the server.

In an SPA, JavaScript updates the displayed content without requiring a complete page reload for every navigation.

### Traditional website vs SPA

**Traditional multi-page application**

Browser requests Page 1

Server returns complete HTML

Browser loads Page 2 with another request

---

**Single Page Application**

Browser loads the application

JavaScript updates the page

API requests fetch required data

Only the necessary content is updated, rather than reloading the entire document.

### How an SPA works

Suppose you are using an online student management system.

1. The browser loads the SPA.
2. JavaScript displays the dashboard.
3. You click Students.
4. The frontend changes the displayed view.
5. It sends an API request to the ASP.NET Core backend.
6. The backend retrieves student data and returns JSON.
7. JavaScript displays the returned students without reloading the entire page.

The ASP.NET Core backend can provide Web APIs while Angular, React or Vue handles the frontend.

### Advantages of SPA

1. **Fast navigation\:** The whole page does not need to reload for every navigation.
2. **Better user experience\:** Interactions can feel smooth and responsive.
3. **Separation of concerns\:** Frontend and backend can be developed independently.
4. **API integration\:** The frontend can communicate with different backend services.
5. **Reduced repeated page rendering\:** The browser can update only the necessary content.

### Disadvantages of SPA

1. Initial loading can be slower because JavaScript application code must be downloaded.
2. SEO can require additional care, depending on the application and rendering approach.
3. More JavaScript is executed in the browser.
4. Application state and client-side routing can increase complexity.
5. Security still requires careful backend validation and authorization.

### What is client-side routing?

Client-side routing means changing the displayed view based on the URL without requesting a completely new HTML page for every navigation.

For example\:

```text
/dashboard
/students
/students/101
/settings
```

An SPA router can display the appropriate view for each URL.

### What is an API in an SPA?

An API allows the frontend and backend to communicate.

For example, an Angular or React application might request\:

```http
GET /api/students
```

The ASP.NET Core Web API might return\:

```json
[
  {
    "id": 1,
    "name": "Ram"
  },
  {
    "id": 2,
    "name": "Sita"
  }
]
```

The frontend receives the JSON and displays the data.

## 6\. Angular

Angular is a frontend web application framework maintained by Google. It is used to build dynamic and structured web applications.

The textbook describes Angular as a client-side JavaScript MVC framework. Modern Angular uses a component-based architecture.

### Important Angular concepts

**1\. Component**

A component represents a part of the user interface.

Examples\:

- Header component
- Login component
- Student list component
- Footer component

**2\. Template**

A template defines the HTML structure displayed by a component.

**3\. Data binding**

Data binding connects component data with the user interface.

For example, if a component has a `name` property, its template can display that value.

**4\. Dependency injection**

Angular has a dependency injection system that allows components and services to receive the objects they need.

**5\. Routing**

Angular Router allows navigation between views without reloading the whole application.

### Advantages of Angular

- Open-source framework.
- Structured application architecture.
- Component-based development.
- Supports data binding.
- Supports dependency injection.
- Provides routing.
- Suitable for large and complex applications.

### Angular and ASP.NET Core

Angular can act as the frontend, while ASP.NET Core provides backend services.

**Angular Frontend**

Components, templates, routing and user interface

HTTP requests and JSON responses

**ASP.NET Core Web API**

Controllers, business logic and authentication

**Database**

SQL Server, SQLite, PostgreSQL, etc.

The Angular application sends HTTP requests to ASP.NET Core. ASP.NET Core processes them and returns data, commonly in JSON format.

### Textbook Angular example

The reference book demonstrates a simple Angular application using JavaScript and AngularJS-style syntax.

A simplified example from that approach looks like\:

```html
<!DOCTYPE html>
<html>
<head>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.2/angular.min.js"></script>
</head>

<body ng-app="myapp">

    <div ng-controller="TestController">
        <h2>{{ message }}</h2>
    </div>

    <script>
        var app = angular.module("myapp", []);

        app.controller("TestController", function ($scope) {
            $scope.message = "Hello Angular!";
        });
    </script>

</body>
</html>
```

This example uses **AngularJS 1.x**, which is the older AngularJS framework. It is not the same as modern Angular.

### Modern Angular

Modern Angular uses TypeScript and components. A simple modern component looks like this\:

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `<h2>{{ message }}</h2>`
})
export class AppComponent {
  message = 'Hello Angular!';
}
```

Here\:

- `@Component` defines an Angular component.
- `selector` specifies its HTML element name.
- `template` defines the displayed HTML.
- `message` is a component property.
- `{{ message }}` displays the property value.

**Textbook vs modern\:** The book's `angular.module()`, `$scope` and `ng-controller` syntax belongs to AngularJS 1.x. Modern Angular uses TypeScript, components and a different application structure. Do not mix these two approaches.

## 7\. React

React is an open-source JavaScript library used to build user interfaces, especially single-page applications.

It was developed by Facebook (now Meta).

Unlike Angular, which is a full frontend framework, React is primarily focused on building the user interface.

### Important React concepts

**1\. Components**

A component is a reusable part of a user interface.

For example\:

- `Header`
- `Footer`
- `Login`
- `StudentList`

**2\. JSX**

JSX is a syntax extension that allows developers to write HTML-like markup inside JavaScript.

Example\:

```jsx
function Welcome() {
    return <h1>Hello React!</h1>;
}
```

**3\. Props**

Props are inputs passed from a parent component to a child component.

```jsx
function Student(props) {
    return <h2>{props.name}</h2>;
}

function App() {
    return <Student name="Ram" />;
}
```

Output\:

```text
Ram
```

**4\. State**

State stores data that can change over time in a component.

For example, a counter can store its current number in state.

Modern React example\:

```jsx
import { useState } from 'react';

function Counter() {
    const [count, setCount] = useState(0);

    return (
        <div>
            <h2>{count}</h2>
            <button onClick={() => setCount(count + 1)}>
                Increase
            </button>
        </div>
    );
}

export default Counter;
```

Explanation\:

- `useState(0)` creates a state variable with initial value `0`\.
- `count` holds the current value.
- `setCount()` updates the value.
- React updates the displayed UI when the state changes.

### Advantages of React

- Component-based development.
- Reusable UI components.
- Virtual DOM-based update approach.
- Large ecosystem.
- Suitable for SPA development.
- Can integrate with ASP.NET Core Web APIs.

### React and ASP.NET Core

A React frontend can communicate with an ASP.NET Core Web API in the same way Angular does.

For example, React can request student information from\:

```text
https://localhost:7000/api/students
```

The API returns JSON, and React displays the results.

### Textbook React example vs modern React

The reference book demonstrates an older React setup using\:

- `require()`
- `React.createClass()`
- `ReactDOM.render()`
- Babel and Webpack

A simplified example of that older style is\:

```javascript
var React = require('react');
var ReactDOM = require('react-dom');

var App = React.createClass({
    render: function () {
        return <h1>Hello React!</h1>;
    }
});

ReactDOM.render(
    <App />,
    document.getElementById('root')
);
```

This is a historical approach. `React.createClass()` is no longer part of modern React.

A modern React component commonly uses function components and JSX\:

```jsx
function App() {
    return <h1>Hello React!</h1>;
}

export default App;
```

Modern React applications commonly use tools such as Vite for project setup and development.

### Create a React project on Arch Linux

Since you use Arch Linux and the .NET CLI, you do not need the Visual Studio-specific steps shown in the textbook.

First check whether Node.js and npm are installed\:

```bash
node --version
npm --version
```

If they are missing, install them using Arch's package manager\:

```bash
sudo pacman -S nodejs npm
```

Create a React application\:

```bash
npm create vite@latest react-demo -- --template react
cd react-demo
npm install
npm run dev
```

Open the local URL displayed in the terminal.

This creates a modern React project using Vite.

## 8\. Vue.js

Vue.js is a progressive JavaScript framework for building user interfaces.

It can be used for small interactive parts of a page or for complete single-page applications.

### Main features of Vue

- Component-based development.
- Reactive data binding.
- Declarative rendering.
- Reusable components.
- Support for SPA development.
- Can be integrated gradually into an existing application.

### Simple Vue example

```html
<!DOCTYPE html>
<html>
<head>
    <script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
</head>
<body>

<div id="app">
    <h2>{{ message }}</h2>
</div>

<script>
    const { createApp } = Vue;

    createApp({
        data() {
            return {
                message: 'Hello Vue!'
            };
        }
    }).mount('#app');
</script>

</body>
</html>
```

Explanation\:

- `createApp()` creates a Vue application.
- `data()` returns the application's data.
- `message` stores the text.
- `{{ message }}` displays that text.
- `mount('#app')` connects the Vue application to the HTML element with ID `app`\.

## 9\. Comparison of jQuery, Angular, React and Vue

| Feature | jQuery | Angular | React | Vue |
|--------|--------|--------|--------|--------|
| Type | JavaScript library | Frontend framework | UI library | Frontend framework |
| Main purpose | Simplifies DOM and JavaScript operations | Complete frontend applications | Building user interfaces | Building user interfaces and applications |
| Components | Not its main model | Yes | Yes | Yes |
| Data binding | Mostly manual DOM updates | Built-in | State and props | Reactive binding |
| Routing | Additional library needed | Angular Router | Additional library commonly used | Vue Router |
| Common language | JavaScript | TypeScript | JavaScript / TypeScript | JavaScript / TypeScript |
| SPA support | Possible, but not its main purpose | Yes | Yes | Yes |

### jQuery vs SPA framework

This is an important conceptual difference.

- jQuery mainly simplifies operations on existing HTML elements.
- Angular, React and Vue are used to build structured frontend applications using components and application state.

For example, jQuery might change the text of a paragraph after a button click. React might update an entire component based on changing application state.

## 10\. Building an ASP.NET Core application with a separate frontend

There are two common development approaches.

**Approach A: ASP.NET Core MVC**

- ASP.NET Core handles routing and controllers.
- Razor generates HTML on the server.
- JavaScript and jQuery add client-side behavior.
- The browser submits forms to MVC actions.

**Approach B: ASP.NET Core Web API + SPA**

- Angular, React or Vue handles the frontend.
- ASP.NET Core Web API handles backend logic.
- The frontend sends HTTP requests.
- The backend returns JSON.
- The frontend updates its own interface.

| ASP.NET Core MVC | Web API + SPA |
|--------|--------|
| Razor views generate HTML | Frontend framework generates UI |
| Server commonly handles page navigation | Client-side router commonly handles navigation |
| MVC controllers can return views | API controllers return data |
| Can use jQuery | Commonly uses Angular, React or Vue |
| Good for server-rendered applications | Good for applications with rich client-side interactions |

Neither approach is universally better. The choice depends on application requirements, team skills, complexity and maintenance needs.

## 11\. Creating a modern Angular application on Arch Linux

The textbook shows Angular project creation through Visual Studio. The concept is the same, but you can use Angular CLI from your terminal.

First check Node.js and npm\:

```bash
node --version
npm --version
```

Install Angular CLI\:

```bash
npm install -g @angular/cli
```

Create and run a project\:

```bash
ng new angular-demo
cd angular-demo
ng serve
```

The terminal displays a local development URL. Open that URL in your browser.

The book's AngularJS examples and Visual Studio instructions are historical. For your modern development environment, use modern Angular CLI and TypeScript.

---

## 12\. Important examination questions

These questions cover the concepts in this chapter and the likely exam areas.

### Short-answer questions

1. What is client-side development?
2. Define JavaScript and mention its uses.
3. What is the DOM?
4. What is an event in JavaScript? Give four examples.
5. Define jQuery. Why is it used?
6. What is a jQuery selector?
7. Explain the purpose of `$(document).ready()`\.
8. What is form validation?
9. Differentiate client-side and server-side validation.
10. Define SPA.
11. What is Angular?
12. What is React?
13. What is Vue.js?
14. What is JSX?
15. What are components in React or Angular?

### Long-answer questions

1. Explain common client-side web technologies used in web application development.
2. Explain JavaScript, its features, functions, events and DOM manipulation.
3. What is jQuery? Explain jQuery selectors, events and DOM manipulation with examples.
4. Explain form validation using JavaScript or jQuery with a suitable example.
5. What is SPA? Explain its working, advantages and disadvantages.
6. Explain Angular and its major features.
7. Explain React and its major features.
8. Compare jQuery, Angular and React.
9. Explain how an ASP.NET Core Web API communicates with a React or Angular frontend.

### Important programming question: jQuery form validation

**Question\:** Write a jQuery program to validate a registration form containing name and email fields. Display an error message if either field is invalid.

The following is a compact exam-style solution\:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Form Validation</title>
    <script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>
</head>
<body>

<form id="myForm">
    Name:
    <input type="text" id="name">
    <span id="nameError"></span>

    <br><br>

    Email:
    <input type="text" id="email">
    <span id="emailError"></span>

    <br><br>

    <button type="submit">Submit</button>
</form>

<script>
$(document).ready(function () {

    $("#myForm").submit(function (event) {

        let valid = true;
        let name = $("#name").val().trim();
        let email = $("#email").val().trim();

        $("#nameError").text("");
        $("#emailError").text("");

        if (name === "") {
            $("#nameError").text("Name is required");
            valid = false;
        }

        if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
            $("#emailError").text("Invalid email");
            valid = false;
        }

        if (!valid) {
            event.preventDefault();
        }
    });

});
</script>

</body>
</html>
```

**How to explain it in an exam\:** The program uses the jQuery `submit()` event to validate user input. It reads values using `val()`, checks whether the name is empty and whether the email matches a basic email pattern. If validation fails, it displays error messages using `text()` and prevents form submission using `event.preventDefault()`\.

---

## 13\. Quick revision

| Topic | Remember this |
|--------|--------|
| JavaScript | Adds interactivity to web pages |
| DOM | Tree-like representation of an HTML document |
| Event | An action such as click, submit or keydown |
| jQuery | Simplifies JavaScript and DOM operations |
| `$()` | jQuery function |
| `$("#id")` | Selects an element by ID |
| `.val()` | Gets or sets an input value |
| `.text()` | Gets or sets text |
| `.click()` | Handles a click event |
| `.submit()` | Handles form submission |
| `.hide()` / `.show()` | Hides or displays elements |
| SPA | Updates views without full-page reloads for each navigation |
| Angular | Frontend framework |
| React | UI library |
| Vue | Progressive frontend framework |
| JSX | HTML-like syntax used in React |
| Component | Reusable part of a user interface |

### Unit 7 progress

**Unit 7 - Client-Side Development** (Completed)

Client-side web technologies

JavaScript fundamentals and events

DOM manipulation

Form validation

jQuery selectors and events

jQuery DOM, CSS and effects

jQuery form validation

SPA concepts

Angular

React

Vue and framework comparison

ASP.NET Core + SPA architecture

**Next: Unit 8 - Securing in ASP.NET Core Application.**

This is an important unit covering authentication, authorization, ASP.NET Core Identity, roles, claims, policies, XSS, SQL Injection, CSRF and Open Redirect. We'll give special attention to the security questions from the past papers.

## Response:
11/30/2026, 4:37:04 PM · gpt-6

> **Locating Unit 8 source PDF in archive**
>
>
> **Inspecting PDF pages and extracting text**
>
>
> **Creating scanned PDF render contact sheets**
>
>
> **OCR Processing All Pages**
>
>
> **Inspecting Partial Text Files**
>
>
> **Extracting CSRF Reference Details via OCR**
>
>
> **Located, inspected, rendered, OCR-processed, and extracted CSRF details**
>
> 
>
> Worked for 3m 34s

# Unit 8 - Securing in ASP.NET Core Applications

This unit explains how to protect web applications from unauthorized access, malicious input and common web attacks.

We'll study five main areas\:

1. **Authentication** - identifying who the user is.
2. **Authorization** - deciding what an authenticated user is allowed to do.
3. **ASP.NET Core Identity** - managing users, passwords and login functionality.
4. **Roles, Claims and Policies** - controlling access to application features.
5. **Web security attacks** - XSS, SQL Injection, CSRF and Open Redirect.

One distinction is especially important for exams\:

- **Authentication\:** Who are you?
- **Authorization\:** What are you allowed to do?

For example, logging in as an administrator proves your identity (authentication). Being allowed to delete student records is a permission (authorization).

## 1\. Authentication in ASP.NET Core

Authentication is the process of verifying the identity of a user who is trying to access an application.

For example, when a user enters an email and password on a login page, the application checks whether those credentials are valid.

If they are valid, the application identifies the user as an authenticated user.

### How authentication works

**1\. User enters login credentials**

Email and password

**2\. Application verifies credentials**

Checks the user's identity

**Valid**

User is authenticated

**Invalid**

Login is rejected

### Authentication in ASP.NET Core

ASP.NET Core provides authentication middleware and authentication handlers.

The authentication system can use different authentication schemes, such as\:

- Cookie authentication
- JWT Bearer authentication
- OpenID Connect
- External authentication providers

For a typical MVC web application, cookie authentication is common.

A simplified cookie authentication flow\:

1. The user submits login credentials.
2. The application verifies the credentials.
3. The server creates an authenticated identity.
4. The server issues an authentication cookie.
5. The browser sends that cookie with subsequent requests.
6. The server uses the cookie to recognize the user.

The authentication cookie is not the user's password. It is a protected authentication ticket.

### Authentication vs Authorization

| Authentication | Authorization |
|--------|--------|
| Verifies identity | Checks permissions |
| Determines who the user is | Determines what the user can do |
| Happens before authorization decisions | Uses the authenticated identity and its information |
| Example: Login | Example: Only Admin can delete users |

**Exam example\:** A student logs into a college portal. Checking the student's username and password is authentication. Allowing only an administrator to manage student records is authorization.

## 2\. ASP.NET Core Identity

ASP.NET Core Identity is a membership system that adds user authentication and account management functionality to ASP.NET Core applications.

It provides features for managing\:

- User registration.
- User login and logout.
- Password management.
- Password hashing.
- User profiles.
- Roles.
- Claims.
- Password reset and account confirmation.
- External login providers.

### Why do we need ASP.NET Core Identity?

Imagine building a college management application.

Without an identity system, you might have to develop all of these features yourself\:

- Registration page.
- Login page.
- Password storage.
- Password verification.
- Logout functionality.
- User management.
- Role management.

ASP.NET Core Identity provides these features instead of requiring you to build everything from scratch.

### Important Identity concepts

| Concept | Meaning |
|--------|--------|
| User | An account registered in the application |
| Password Hash | A protected representation of the password used for verification |
| Role | A group of permissions or responsibilities assigned to users |
| Claim | A piece of information about a user |
| Identity | The authenticated user's identity and associated claims |
| Sign-in | Establishes an authenticated session |

### Creating an ASP.NET Core MVC application with Identity

The reference book describes creating an MVC application with Individual User Accounts through Visual Studio.

For your Arch Linux environment, we can use the .NET CLI instead.

Create an MVC application\:

```bash
dotnet new mvc -n IdentityDemo
cd IdentityDemo
```

The reference book demonstrates Identity using an Entity Framework Core database context and Identity services.

A simplified textbook-style registration in `Startup.cs` looks like this\:

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddDbContext<ApplicationDbContext>(options =>
        options.UseSqlServer(
            Configuration.GetConnectionString("DefaultConnection")));

    services.AddDefaultIdentity<IdentityUser>()
        .AddEntityFrameworkStores<ApplicationDbContext>();

    services.AddControllersWithViews();
    services.AddRazorPages();
}
```

Here\:

- `AddDbContext()` registers the database context.
- `AddDefaultIdentity<IdentityUser>()` configures the default Identity user system.
- `AddEntityFrameworkStores()` stores Identity information through Entity Framework Core.
- `AddControllersWithViews()` enables MVC.
- `AddRazorPages()` enables Razor Pages, which the Identity UI can use.

The book uses SQL Server and the older `Startup.cs` hosting style.

### Modern ASP.NET Core configuration

In modern ASP.NET Core, the configuration is generally placed in `Program.cs`\.

For example\:

```csharp
using Microsoft.AspNetCore.Identity;
using Microsoft.EntityFrameworkCore;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseSqlite(
        builder.Configuration.GetConnectionString("DefaultConnection")));

builder.Services
    .AddDefaultIdentity<IdentityUser>()
    .AddEntityFrameworkStores<ApplicationDbContext>();

builder.Services.AddControllersWithViews();
builder.Services.AddRazorPages();

var app = builder.Build();

app.UseHttpsRedirection();
app.UseStaticFiles();

app.UseRouting();

app.UseAuthentication();
app.UseAuthorization();

app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");

app.MapRazorPages();

app.Run();
```

This example assumes that you have created `ApplicationDbContext`, installed the appropriate Identity and SQLite EF Core packages, and configured the `DefaultConnection` connection string.

**Important difference\:**

| Textbook approach | Modern approach |
|--------|--------|
| `Startup.cs` | `Program.cs` |
| `ConfigureServices()` | `builder.Services` |
| `Configure()` | Middleware configured on `app` |
| `UseAuthentication()` | Still used |
| `UseAuthorization()` | Still used |
| `AddDefaultIdentity()` | Still available in supported Identity setups |

The concepts remain the same, even though the hosting configuration has changed.

### Authentication middleware order

This is important\:

```csharp
app.UseRouting();

app.UseAuthentication();
app.UseAuthorization();

app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");
```

- `UseAuthentication()` identifies the user.
- `UseAuthorization()` checks whether the identified user has permission.
- Routing and endpoint execution work with these middleware components.

Authentication must run before authorization so that authorization can use the authenticated user's identity.

## 3\. Authorization in ASP.NET Core

Authorization determines whether a user is allowed to perform a particular operation or access a resource.

For example, consider an online shopping application\:

| User | Allowed operation |
|--------|--------|
| Administrator | Add, update and delete products |
| Sales employee | View completed orders |
| Customer | Browse products and place orders |

All three users may be authenticated, but their permissions differ.

### Authorization in ASP.NET Core MVC

The reference book explains authorization using the `[Authorize]` attribute.

Example\:

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;

public class HomeController : Controller
{
    [Authorize]
    public IActionResult About()
    {
        return View();
    }
}
```

Here, `[Authorize]` means that only authenticated users can access the `About` action.

If an unauthenticated user tries to access it, the authentication system can challenge the user. With cookie authentication configured for an MVC application, this commonly redirects the user to the login page.

### Allowing anonymous access

Sometimes a page should be accessible without login.

Use `[AllowAnonymous]`\:

```csharp
[AllowAnonymous]
public IActionResult Login()
{
    return View();
}
```

This allows anonymous users to access the action even when authorization is applied at a broader level.

### Securing an entire controller

```csharp
[Authorize]
public class AdminController : Controller
{
    public IActionResult Index()
    {
        return View();
    }

    public IActionResult Users()
    {
        return View();
    }
}
```

Both actions require an authenticated user.

### Securing individual actions

```csharp
public class AdminController : Controller
{
    [Authorize]
    public IActionResult Dashboard()
    {
        return View();
    }

    [AllowAnonymous]
    public IActionResult PublicInfo()
    {
        return View();
    }
}
```

Only the `Dashboard` action requires authentication.

## 4\. Role-based authorization

A role is a named group that represents a user's responsibilities in an application.

Examples\:

- Administrator
- Manager
- Employee
- Student
- Teacher

Role-based authorization checks whether a user belongs to a particular role.

### Example: Only Admin can delete records

```csharp
[Authorize(Roles = "Admin")]
public IActionResult Delete(int id)
{
    // Delete record
    return View();
}
```

Only users belonging to the `Admin` role can access this action.

### Multiple roles

```csharp
[Authorize(Roles = "Admin,Manager")]
public IActionResult Manage()
{
    return View();
}
```

This allows a user who belongs to either `Admin` or `Manager` to access the action.

### Applying roles to a controller

```csharp
[Authorize(Roles = "Admin")]
public class AdminController : Controller
{
    public IActionResult Dashboard()
    {
        return View();
    }

    [Authorize(Roles = "Manager")]
    public IActionResult Reports()
    {
        return View();
    }
}
```

Here, the controller requires the Admin role. The additional Manager requirement on `Reports` is also enforced. In practice, multiple authorization requirements applied at different levels are combined, not treated as alternatives.

**Important exam distinction\:**

- `[Authorize]` - requires authentication by default.
- `[Authorize(Roles = "Admin")]` - requires the Admin role.
- `[AllowAnonymous]` - permits anonymous access.

## 5\. Claims-based authorization

A claim is a piece of information about a user, represented as a type and a value.

For example\:

| Claim type | Claim value |
|--------|--------|
| Name | Ram |
| Email | ram\@example.com |
| EmployeeNumber | 101 |
| Department | IT |
| DateOfBirth | 2000-01-01 |

The textbook explains that claims describe what the subject *is*, rather than directly describing what the subject can do.

For example, an employee might have a claim\:

```text
EmployeeNumber = 101
```

The application can use this information to decide whether the employee is permitted to access a particular feature.

### Creating a claim

A simplified C\# example\:

```csharp
using System.Security.Claims;

var claims = new List<Claim>
{
    new Claim(ClaimTypes.Name, "Ram"),
    new Claim(ClaimTypes.Email, "ram@example.com"),
    new Claim("EmployeeNumber", "101")
};

var identity = new ClaimsIdentity(
    claims,
    "MyAuthentication");

var principal = new ClaimsPrincipal(identity);
```

This creates an identity containing three claims.

This example constructs an identity; a real application must authenticate the user and establish the identity through its configured authentication scheme.

### Reading claims

```csharp
var employeeNumber =
    User.FindFirst("EmployeeNumber")?.Value;
```

`User` represents the current authenticated principal in a controller.

The code reads the value of the `EmployeeNumber` claim.

## 6\. Policy-based authorization

Policy-based authorization provides a flexible way to define access requirements.

Instead of writing the same authorization logic repeatedly, you create a policy once and apply it to controllers or actions.

### Example: EmployeeOnly policy

The textbook uses an `EmployeeOnly` policy that checks whether an identity contains an `EmployeeNumber` claim.

**Textbook-style Startup.cs registration\:**

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddControllersWithViews();

    services.AddAuthorization(options =>
    {
        options.AddPolicy("EmployeeOnly", policy =>
            policy.RequireClaim("EmployeeNumber"));
    });
}
```

Apply the policy\:

```csharp
[Authorize(Policy = "EmployeeOnly")]
public IActionResult VacationBalance()
{
    return View();
}
```

A user must have the `EmployeeNumber` claim to access the action.

### Modern Program.cs equivalent

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllersWithViews();

builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("EmployeeOnly", policy =>
        policy.RequireClaim("EmployeeNumber"));
});

var app = builder.Build();
```

The policy definition is conceptually identical. Only the registration location changes.

### Requiring a particular claim value

The textbook also shows that a claim can be checked for a particular value.

```csharp
services.AddAuthorization(options =>
{
    options.AddPolicy("Founders", policy =>
        policy.RequireClaim("EmployeeNumber", "1", "2", "3"));
});
```

This policy accepts an identity whose `EmployeeNumber` claim has one of the listed values.

### Policy vs Role vs Claim

| Role-based | Claim-based | Policy-based |
|--------|--------|--------|
| Checks role membership | Checks user information | Checks defined requirements |
| Example: Admin | Example: Department = IT | Example: EmployeeOnly |
| Useful for broad responsibilities | Useful for user attributes | Useful for flexible access rules |

A policy can contain claim requirements, role requirements and custom requirements.

## 7\. Securing controllers and action methods

The reference book explains that authorization can be applied at different levels\:

1. Controller level.
2. Action method level.
3. Razor Pages level.
4. Policy-based authorization.

Example\:

```csharp
[Authorize]
public class StudentController : Controller
{
    public IActionResult Index()
    {
        return View();
    }

    [Authorize(Roles = "Admin")]
    public IActionResult Delete(int id)
    {
        return View();
    }
}
```

The controller requires an authenticated user, and the `Delete` action additionally requires the Admin role.

### Important note: Authentication is not the same as permission

A user being logged in does not mean that they should have access to every action.

For example, a logged-in student should not automatically be allowed to delete another student's records.

Authorization must be applied to sensitive actions on the server, not just by hiding buttons in the user interface.

---

# 8\. Common web security vulnerabilities

The reference book discusses four important attacks\:

1. Cross-Site Scripting (XSS).
2. SQL Injection.
3. Cross-Site Request Forgery (CSRF).
4. Open Redirect.

These are especially important for your examination.

## 8.1 Cross-Site Scripting (XSS)

**Cross-Site Scripting (XSS)** is a security vulnerability in which an attacker injects malicious client-side scripts, usually JavaScript, into a web page that other users visit.

When the victim's browser loads the affected page, the injected script can execute.

### How XSS works

Imagine a website where users can submit comments.

A normal comment might be\:

```text
This website is useful!
```

An attacker instead submits\:

```html
<script>
    alert("Your account is compromised!");
</script>
```

If the application stores and displays this input without proper encoding, the browser may execute the injected JavaScript.

**Simplified XSS attack flow**

**1\. Attacker submits malicious script**

**2\. Vulnerable website stores or returns it**

**3\. Another user opens the affected page**

**4\. Browser executes the injected script**

### What can an XSS attack do?

- Steal sensitive information accessible to the injected script.
- Perform actions as the victim within the application.
- Modify page content.
- Redirect users to malicious websites.
- Access information stored in browser storage that is accessible to JavaScript.

An `HttpOnly` authentication cookie cannot be read directly by JavaScript, but XSS can still be dangerous because the malicious script may perform actions through the victim's authenticated browser.

### Types of XSS

The three commonly discussed types are\:

| Type | Explanation |
|--------|--------|
| Stored XSS | Malicious script is saved by the application and later displayed to users |
| Reflected XSS | Malicious input is immediately included in a server response |
| DOM-based XSS | Client-side JavaScript handles untrusted input unsafely and modifies the DOM |

### How to prevent XSS

The reference book emphasizes the following techniques\:

1. Never insert untrusted input into HTML without appropriate encoding.
2. Use Razor's automatic output encoding.
3. Avoid inserting untrusted input directly into JavaScript.
4. Use safe DOM APIs and appropriate encoders.
5. Validate input where appropriate, but never rely on validation alone.
6. Avoid using raw HTML output for untrusted data.

### Razor automatic output encoding

ASP.NET Core Razor automatically encodes ordinary output.

Example\:

```cshtml
@{
    var untrustedInput = "<script>alert('Hello')</script>";
}

<p>@untrustedInput</p>
```

Razor encodes special characters instead of treating the value as executable HTML.

The browser displays the text rather than executing the script.

This is safer than\:

```cshtml
@Html.Raw(untrustedInput)
```

`Html.Raw()` bypasses normal HTML encoding. Do not use it with untrusted input.

### Safe handling of JavaScript data

The book also discusses placing values in HTML data attributes and retrieving them in JavaScript.

For example\:

```cshtml
<div id="data"
     data-message="@Model.Message">
</div>

<script>
    const element = document.getElementById("data");

    const message = element.dataset.message;

    console.log(message);
</script>
```

The value is rendered through Razor's HTML encoding. JavaScript reads it as data instead of constructing executable script markup.

**Exam takeaway\:** XSS occurs when untrusted input is executed as script in another user's browser. Prevent it primarily through context-appropriate output encoding and safe DOM handling.

## 8.2 SQL Injection

**SQL Injection (SQLi)** is a security attack in which an attacker inserts malicious SQL code into application input to manipulate database queries.

It can allow an attacker to\:

- Read unauthorized data.
- Bypass login checks.
- Modify database records.
- Delete database tables or records.
- Access sensitive information.

### How SQL Injection works

Suppose an application builds a SQL query by directly concatenating user input.

```csharp
string username = Request.Query["username"];

string query =
    "SELECT * FROM Users WHERE Username = '" +
    username + "'";
```

The application expects a normal username.

But an attacker can provide input that changes the meaning of the SQL query.

For example, a malicious username might contain SQL syntax that causes the condition to always evaluate as true.

The problem is that user input is being treated as part of the SQL command rather than as data.

### Example of vulnerable SQL

```csharp
string query =
    "SELECT * FROM Users WHERE Username = '" +
    username + "' AND Password = '" +
    password + "'";
```

This is dangerous because input values are directly joined into SQL.

### How to prevent SQL Injection

The most important prevention technique is **parameterized queries**\.

Instead of joining input into the SQL statement, define parameters and pass the input separately.

Safe example using ADO.NET\:

```csharp
string query =
    "SELECT * FROM Users WHERE Username = @Username";

using var connection = new SqlConnection(connectionString);

using var command = new SqlCommand(query, connection);

command.Parameters.AddWithValue("@Username", username);

connection.Open();

using var reader = command.ExecuteReader();
```

Here\:

- `@Username` is a SQL parameter.
- The username is passed separately.
- The database treats the value as data rather than SQL code.

### SQL Injection in EF Core

Entity Framework Core LINQ queries normally parameterize values.

For example\:

```csharp
var user = await db.Users
    .FirstOrDefaultAsync(u => u.Username == username);
```

This is generally safer than building raw SQL by concatenating user input.

However, raw SQL must still be handled carefully. Use parameterized APIs rather than constructing SQL strings with untrusted values.

### SQL Injection vs XSS

| SQL Injection | XSS |
|--------|--------|
| Targets the database | Targets users' browsers |
| Injects malicious SQL | Injects malicious client-side scripts |
| Can expose or modify database data | Can manipulate pages or perform actions as users |
| Prevent using parameterized queries | Prevent using output encoding and safe DOM handling |

## 8.3 Cross-Site Request Forgery (CSRF)

**Cross-Site Request Forgery (CSRF)** is an attack in which an attacker tricks an authenticated user's browser into sending an unwanted request to a website where the user is already logged in.

The browser may automatically include the user's authentication cookie with the request.

### Example

Imagine that a user is logged in to a banking application.

The application provides a money transfer operation.

An attacker creates a malicious page containing a form that submits a transfer request to the banking website.

If the user visits that malicious page while still logged in, the browser may send the request with the user's authentication cookie.

If the application does not properly protect the operation, the request may be processed as if the user intended it.

**Simplified CSRF attack flow**

**1\. User logs into a trusted website**

Browser receives an authentication cookie

**2\. User visits an attacker's website**

**3\. Malicious page sends a request to the trusted website**

Browser may attach the authentication cookie

**4\. Vulnerable application processes the unwanted request**

### How to prevent CSRF

ASP.NET Core provides **Anti-Forgery Tokens**\.

An anti-forgery token is a security value used to verify that a form submission originated from the expected application rather than from an unrelated malicious page.

The application checks the token when processing a protected request.

### Anti-forgery token in ASP.NET Core MVC

The reference book explains using the Form Tag Helper and the `[ValidateAntiForgeryToken]` attribute.

Example Razor view\:

```cshtml
<form asp-action="Transfer" method="post">

    <input type="text" name="accountNumber" />

    <input type="number" name="amount" />

    <button type="submit">Transfer</button>

</form>
```

The ASP.NET Core Form Tag Helper automatically generates an anti-forgery token for applicable POST forms.

Controller\:

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public IActionResult Transfer(
    string accountNumber,
    decimal amount)
{
    // Process transfer only after validation

    return View();
}
```

Here\:

- `[HttpPost]` restricts the action to POST requests.
- `[ValidateAntiForgeryToken]` validates the anti-forgery token.
- If the token is missing or invalid, the request is rejected.

### Textbook vs modern ASP.NET Core

The book shows the same core approach\:

- Generate a token in the form.
- Send it with the POST request.
- Validate it on the server.

Modern ASP.NET Core MVC continues to support this approach.

The Form Tag Helper normally generates the token automatically. If you use a plain HTML form without the Form Tag Helper, you may need to generate the token explicitly using `@Html.AntiForgeryToken()`\.

For AJAX requests, the token must also be sent in the expected request header or form field.

### CSRF vs XSS

| CSRF | XSS |
|--------|--------|
| Tricks a logged-in user's browser into sending an unwanted request | Injects malicious script into a page |
| Exploits trust in the user's authenticated session | Exploits unsafe handling of untrusted content |
| Prevent with anti-forgery tokens and appropriate cookie protections | Prevent with output encoding and safe DOM handling |

## 8.4 Open Redirect Attack

An **Open Redirect** vulnerability occurs when an application redirects a user to an arbitrary URL supplied by an attacker.

### Example

Suppose an application has a login page that accepts a return URL.

After login, it redirects the user to the supplied URL.

A legitimate URL might be\:

```text
https://example.com/Account/Login?returnUrl=/Home/Index
```

But an attacker might construct a URL containing an external malicious destination.

The user may trust the original website's domain and click the link, only to be redirected somewhere dangerous.

### How to prevent Open Redirect

The reference book explains using local URL validation before performing redirects.

In ASP.NET Core, use `LocalRedirect()` or `Url.IsLocalUrl()`\.

**Example using LocalRedirect\:**

```csharp
public IActionResult Login(string returnUrl)
{
    if (!string.IsNullOrEmpty(returnUrl) &&
        Url.IsLocalUrl(returnUrl))
    {
        return LocalRedirect(returnUrl);
    }

    return RedirectToAction("Index", "Home");
}
```

Explanation\:

- `returnUrl` contains the destination.
- `Url.IsLocalUrl()` checks whether it is a local URL.
- `LocalRedirect()` redirects only to a local URL.
- Otherwise, the user is redirected to the application's home page.

This prevents an attacker from supplying an arbitrary external destination.

**Exam takeaway\:** An Open Redirect attack exploits unsafe redirection using a user-controlled URL. Validate the destination and only redirect to trusted local URLs when appropriate.

---

# 9\. Summary of all four security attacks

This table is particularly useful for last-minute revision.

| Attack | Meaning | Main prevention |
|--------|--------|--------|
| XSS | Injecting malicious scripts into web pages | Output encoding, safe DOM APIs |
| SQL Injection | Injecting SQL commands through user input | Parameterized queries |
| CSRF | Tricking an authenticated browser into sending unwanted requests | Anti-forgery tokens |
| Open Redirect | Redirecting users to malicious external websites | Validate local redirect URLs |

**Remember these four keywords\:**

- XSS → Output Encoding
- SQL Injection → Parameterized Queries
- CSRF → Anti-Forgery Token
- Open Redirect → Local URL Validation

# 10\. Important examination questions

These questions follow the topics in your Unit 8 reference chapter and the syllabus.

### Short-answer questions

1. Define authentication.
2. Define authorization.
3. Differentiate authentication and authorization.
4. What is ASP.NET Core Identity?
5. What is cookie authentication?
6. What is the purpose of the `[Authorize]` attribute?
7. What is the purpose of `[AllowAnonymous]`?
8. Define role-based authorization.
9. What is a claim?
10. What is policy-based authorization?
11. What is XSS?
12. What is SQL Injection?
13. What is CSRF?
14. What is an Anti-Forgery Token?
15. What is an Open Redirect attack?

### Long-answer questions

1. Explain authentication and authorization in ASP.NET Core.
2. Explain ASP.NET Core Identity and its features.
3. Explain how to configure authentication and authorization in an ASP.NET Core application.
4. Explain role-based authorization with a suitable example.
5. Explain claims-based and policy-based authorization.
6. Explain how to secure controllers and action methods using authorization attributes.
7. What is XSS? Explain its effects and prevention techniques.
8. What is SQL Injection? Explain how parameterized queries prevent it.
9. Explain CSRF attacks and how ASP.NET Core prevents them.
10. What is an Open Redirect attack? Explain its prevention with an ASP.NET Core example.

### Important programming questions

**Q1. Secure an action so that only Admin users can access it.**

```csharp
[Authorize(Roles = "Admin")]
public IActionResult Delete(int id)
{
    return View();
}
```

**Q2. Create an authorization policy that requires an EmployeeNumber claim.**

```csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("EmployeeOnly", policy =>
        policy.RequireClaim("EmployeeNumber"));
});
```

Apply it\:

```csharp
[Authorize(Policy = "EmployeeOnly")]
public IActionResult VacationBalance()
{
    return View();
}
```

**Q3. Prevent SQL Injection using a parameterized query.**

```csharp
string query =
    "SELECT * FROM Books WHERE Price > @Price";

using var command = new SqlCommand(query, connection);

command.Parameters.AddWithValue("@Price", 1000);
```

**Q4. Protect an MVC POST action against CSRF.**

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public IActionResult Register(Student student)
{
    if (!ModelState.IsValid)
        return View(student);

    return RedirectToAction("Index");
}
```

**Q5. Prevent Open Redirect.**

```csharp
if (Url.IsLocalUrl(returnUrl))
{
    return LocalRedirect(returnUrl);
}

return RedirectToAction("Index", "Home");
```

---

# 11\. Unit 8 final revision sheet

**Unit 8 - Security** (Completed)

**Authentication**

Verifies user identity

**Authorization**

Checks user permissions

**ASP.NET Core Identity**

User, password, login and account management

**Cookie Authentication**

Maintains authenticated sessions through cookies

**Roles**

Groups of users with common responsibilities

**Claims**

Information about an authenticated user

**Policies**

Reusable authorization requirements

**XSS**

Output encoding and safe DOM handling

**SQL Injection**

Parameterized SQL queries

**CSRF**

Anti-forgery tokens

**Open Redirect**

Local URL validation

# 12\. What remains - Unit 9

**Unit 9 - Hosting and Deploying ASP.NET Core Applications** (Next)

This is the final syllabus unit. It covers\:

1. Application servers and hosting models.
2. IIS, Nginx and Apache.
3. ASP.NET Core Module and Kestrel.
4. Docker and containerization.
5. Publishing ASP.NET Core applications.
6. Deploying applications to Azure Cloud.

The 2082 paper specifically asks about traditional virtual machines versus Docker containers, so we'll give that topic special attention.

After Unit 9, we'll move to a focused final revision using the new-course 2082 paper and the overlapping questions from the older papers.

## Response:
11/30/2026, 4:41:32 PM · gpt-6

> **Searched uploaded archives for Unit 9 content**
>
> 
>
> **Inspecting Archive Contents for Unit 9**
>
>
> **Extracting and Inspecting PDF Pages**
>
>
> **Rendering PDF page contact sheets**
>
>
> **Rendering PDF Pages at High Resolution**
>
>
> **Planning the tutorial**
>
> I’m organizing a thorough, beginner-friendly guide around web servers, ASP.NET Core hosting models, Kestrel, IIS, reverse proxies, Apache, Nginx, Docker, Arch Linux, and Azure deployment.
>
> **Planned the tutorial**
>
> 
>
> **Inspected Unit 9 archive and analyzed rendered PDF pages**
>
> 
>
> Worked for 3m 14s

# Unit 9 - Hosting and Deploying ASP.NET Core Applications

This is the **final unit of your syllabus**\. It explains how an ASP.NET Core application moves from your development computer to a server where other people can access it.

We'll cover\:

1. Application servers and hosting models.
2. IIS, Nginx and Apache.
3. Kestrel and the ASP.NET Core Module.
4. Docker and containerization.
5. Publishing an ASP.NET Core application.
6. Deploying an application to Microsoft Azure.

The 2082 examination specifically asks about **traditional virtual machines versus Docker containers**, so we'll cover that carefully.

## 1\. What is hosting and deployment?

After developing a web application, we need to make it available to other people through the internet or a private network.

Two important terms\:

**Hosting\:** Running a web application on a server so that users can access it.

**Deployment\:** Preparing and installing or publishing an application into an environment where it can run.

For example, suppose you develop a student management system using ASP.NET Core MVC on your Arch Linux computer.

- During development, you run it locally using `dotnet run`\.
- Other people cannot normally access it from the public internet.
- You publish the application and place it on a server.
- The server runs the application and accepts users' HTTP requests.

That process is part of hosting and deployment.

## 2\. Web server

A web server is software that accepts HTTP requests from clients and sends HTTP responses.

For example, when you open a website in your browser\:

1. The browser sends an HTTP request.
2. The web server receives the request.
3. It processes the request or forwards it to the application.
4. The application generates a response.
5. The web server sends the response to the browser.

### Common web server ports

| Protocol | Default port |
|--------|--------|
| HTTP | 80 |
| HTTPS | 443 |

A port is a communication endpoint through which network traffic reaches a service.

For example\:

```text
http://example.com:80
https://example.com:443
```

Browsers normally omit these default port numbers from the displayed URL.

### Web servers used with ASP.NET Core

The reference textbook discusses three web servers\:

- Microsoft IIS
- Apache
- Nginx

Let's understand each one.

## 3\. Microsoft IIS

Microsoft IIS stands for **Internet Information Services**\.

It is a web server developed by Microsoft and runs on Windows.

It can host web applications and services, including ASP.NET applications.

### Advantages of IIS

1. Developed and supported by Microsoft.
2. Integrates with the Windows ecosystem.
3. Supports ASP.NET and other Microsoft technologies.
4. Integrates with other Microsoft services, including SQL Server.
5. Provides tools for managing websites and application pools.

### Disadvantages of IIS

1. It is primarily a Windows hosting solution.
2. It is not the usual choice for Linux servers.
3. Hosting environments can involve Windows licensing and administration costs.

**Example\:** An organization running Windows Server may use IIS to host its ASP.NET Core application.

## 4\. Apache Web Server

Apache HTTP Server is an open-source web server developed and maintained by the Apache Software Foundation.

It can run on multiple operating systems, including Linux, Windows and macOS.

### Advantages of Apache

1. Open source and free to use.
2. Cross-platform.
3. Flexible configuration through modules.
4. Strong community support.
5. Supports security and access-control features.
6. Can work as a reverse proxy for ASP.NET Core applications.

The textbook particularly discusses Apache being commonly used with Linux.

## 5\. Nginx Web Server

Nginx is an open-source web server that can also work as a reverse proxy, load balancer and HTTP cache.

It is known for its efficient handling of many concurrent connections.

### Advantages of Nginx

1. Open source.
2. High performance.
3. Lightweight architecture.
4. Can handle large numbers of concurrent connections.
5. Can work as a reverse proxy.
6. Useful for managing traffic and distributing requests.

### Apache vs Nginx vs IIS

| Feature | IIS | Apache | Nginx |
|--------|--------|--------|--------|
| Developer | Microsoft | Apache Software Foundation | Nginx, Inc. and open-source community |
| Open source | No | Yes | Yes, core version |
| Main OS | Windows | Cross-platform | Cross-platform |
| ASP.NET Core support | Yes | Yes, commonly as reverse proxy | Yes, commonly as reverse proxy |
| Common role | Web server and application hosting | Web server and reverse proxy | Web server, reverse proxy and load balancer |

**Important for your exam\:** IIS is Microsoft's Windows web server, Apache is a cross-platform open-source web server, and Nginx is an efficient web server often used as a reverse proxy.

## 6\. Kestrel Web Server

Kestrel is the default cross-platform web server included with ASP.NET Core.

It accepts HTTP requests and passes them to the ASP.NET Core application.

Unlike IIS, Kestrel can run on Linux, Windows and macOS.

### Why do we need Kestrel?

ASP.NET Core applications need a server to listen for incoming HTTP requests.

Kestrel provides this server functionality.

For example, when you execute\:

```bash
dotnet run
```

An ASP.NET Core application commonly starts using Kestrel and displays a local address such as\:

```text
Now listening on: http://localhost:5000
```

The exact port can vary according to the launch configuration.

### Advantages of Kestrel

1. Cross-platform.
2. Included with ASP.NET Core.
3. High performance.
4. Supports HTTP and HTTPS.
5. Works directly or behind a reverse proxy.
6. Suitable for Linux-based ASP.NET Core hosting.

### How Kestrel works

**Client / Browser**

Sends HTTP request

**Kestrel Web Server**

Receives and processes the HTTP connection

**ASP.NET Core Application**

Middleware, routing, controllers and application logic

Kestrel is the server; ASP.NET Core is the application that runs on it.

These are related but different things.

## 7\. Using a reverse proxy server

A reverse proxy is a server that receives client requests and forwards them to another server that hosts the application.

For example, Nginx can receive public HTTP/HTTPS traffic and forward it to Kestrel running on an internal port.

### Why use a reverse proxy?

A reverse proxy can provide\:

- SSL/TLS termination (HTTPS handling).
- Load balancing.
- Request filtering.
- Centralized logging.
- Security controls.
- Management of public traffic.

### ASP.NET Core behind a reverse proxy

**Internet / Browser**

**Nginx / Apache / IIS**

Reverse proxy receives public requests

**Kestrel**

Receives forwarded requests

**ASP.NET Core Application**

Processes the request

For example\:

- Nginx listens on public port 443.
- Kestrel listens on an internal port such as 5000.
- Nginx forwards requests to Kestrel.
- Kestrel passes them into the ASP.NET Core application.

The application response travels back through Kestrel and Nginx to the browser.

**Important\:** A reverse proxy is not the same thing as Kestrel. Nginx or Apache can sit in front of Kestrel; they do not replace the ASP.NET Core application.

---

# 8\. Hosting models in ASP.NET Core

The reference textbook explains two hosting models\:

1. Out-of-process hosting.
2. In-process hosting.

These describe how an ASP.NET Core application runs in relation to the hosting server, particularly IIS.

## 8.1 Out-of-process hosting

In out-of-process hosting, the ASP.NET Core application runs in a separate process from the front-end web server.

Kestrel is used to host the application.

For example, when using IIS as a reverse proxy\:

1. The browser sends a request to IIS.
2. IIS receives the request.
3. The ASP.NET Core Module forwards it to Kestrel.
4. Kestrel sends it to the ASP.NET Core application.
5. The application processes the request.
6. The response returns through Kestrel and IIS.

**Out-of-process hosting**

**Internet / Browser**

**IIS process**

ASP.NET Core Module

**Separate application process**

Kestrel

ASP.NET Core Application

### Advantages

- Application runs independently of the IIS worker process.
- Kestrel provides the HTTP server for the application.
- The reverse proxy can manage public-facing traffic.

### Disadvantages

- Requests pass through an additional server layer.
- There can be additional communication overhead between processes.

## 8.2 In-process hosting

In-process hosting runs the ASP.NET Core application inside the IIS worker process.

In this hosting model, IIS uses `IISHttpServer` rather than Kestrel to receive HTTP requests.

### How it works

1. The browser sends an HTTP request.
2. IIS receives it.
3. The ASP.NET Core application runs inside the IIS worker process.
4. The application processes the request.
5. IIS sends the response to the browser.

**In-process hosting**

**Internet / Browser**

**IIS Worker Process (w3wp.exe)**

IIS HTTP Server

ASP.NET Core Application

### Advantages

- Direct communication inside the IIS worker process.
- Avoids the separate Kestrel process used in the out-of-process IIS model.
- Can provide better performance for IIS-hosted applications.

### Disadvantages

- The application runs within the IIS worker process.
- It is tied to the IIS hosting environment.
- It is not the hosting model used for Linux with Nginx or Apache.

### In-process vs out-of-process hosting

| Feature | In-process | Out-of-process |
|--------|--------|--------|
| Application process | Inside IIS worker process | Separate process |
| HTTP server | IIS HTTP Server | Kestrel |
| Kestrel used? | No | Yes |
| Communication | Within IIS process | Between IIS and application process |
| Common use | IIS hosting | IIS reverse proxy with Kestrel |
| Performance | Avoids extra process hop | Has inter-process communication overhead |

**Important textbook clarification\:** The book discusses the two models in the context of IIS. In modern ASP.NET Core, in-process hosting is an IIS-specific hosting option. Nginx and Apache normally act as reverse proxies in front of Kestrel; they do not host ASP.NET Core using IIS's in-process model.

Also, the book's version-specific statements about which model is the default should not be memorized as universal rules. Hosting behavior depends on the server and ASP.NET Core version.

## 9\. ASP.NET Core Module (ANCM)

The **ASP.NET Core Module (ANCM)** is a native IIS module that integrates ASP.NET Core applications with the IIS web server.

It supports two main functions\:

1. Hosts an ASP.NET Core application inside the IIS worker process (in-process hosting).
2. Forwards requests to a backend ASP.NET Core application running on Kestrel (out-of-process hosting).

### Responsibilities of ASP.NET Core Module

- Starts the ASP.NET Core application.
- Manages the application process in out-of-process hosting.
- Forwards incoming requests to Kestrel.
- Handles communication between IIS and the application.
- Helps capture startup errors and diagnostic output.
- Supports environment configuration and other hosting integration tasks.

### Simple comparison

| Kestrel | ASP.NET Core Module |
|--------|--------|
| Web server | IIS integration module |
| Receives HTTP requests | Connects IIS to ASP.NET Core |
| Cross-platform | Used with IIS on Windows |
| Can run independently | Works as part of IIS hosting |

### Understanding the textbook configuration

The textbook shows this property in the `.csproj` file\:

```xml
<PropertyGroup>
    <AspNetCoreHostingModel>OutOfProcess</AspNetCoreHostingModel>
</PropertyGroup>
```

This selects out-of-process hosting for IIS.

For in-process hosting\:

```xml
<PropertyGroup>
    <AspNetCoreHostingModel>InProcess</AspNetCoreHostingModel>
</PropertyGroup>
```

The property is relevant to IIS hosting. It does not make Nginx or Apache use IIS's hosting modes.

The published IIS configuration can contain a `web.config` file with an `aspNetCore` element, which is used by ANCM.

**For your exam\:** Remember that ANCM is a native IIS module that either hosts the application inside IIS or forwards requests to Kestrel.

---

# 10\. Deploying ASP.NET Core applications on Linux

This section is particularly relevant to your Arch Linux environment.

The reference book demonstrates deployment on Linux using\:

- A published ASP.NET Core application.
- Kestrel.
- Apache as a reverse proxy.
- A systemd service to keep the application running.

The textbook uses Ubuntu/Debian commands such as `apt-get`\. Since you use Arch Linux, we will preserve the same deployment concepts but use Arch-compatible commands where appropriate.

### Step 1: Publish the ASP.NET Core application

Publishing prepares the application and its dependencies for deployment.

Create an MVC application\:

```bash
dotnet new mvc -n DeployDemo
cd DeployDemo
```

Publish it\:

```bash
dotnet publish -c Release -o ./publish
```

Explanation\:

- `dotnet publish` prepares deployment output.
- `-c Release` builds using Release configuration.
- `-o ./publish` places the published files in the `publish` directory.

Your output will contain files such as\:

```text
publish/
├── DeployDemo.dll
├── DeployDemo.deps.json
├── DeployDemo.runtimeconfig.json
├── appsettings.json
└── wwwroot/
```

The exact output depends on the project and publishing options.

### Framework-dependent vs self-contained deployment

**Framework-dependent deployment**

The target server must have a compatible .NET runtime installed.

Example\:

```bash
dotnet publish -c Release -o ./publish
```

Run it on a server with the required runtime\:

```bash
dotnet DeployDemo.dll
```

**Self-contained deployment**

The application includes the required .NET runtime files, so the server does not need a separately installed .NET runtime.

For example, for Linux x64\:

```bash
dotnet publish -c Release -r linux-x64 --self-contained true -o ./publish
```

Run the generated executable\:

```bash
./publish/DeployDemo
```

The target architecture must match the deployment target.

| Framework-dependent | Self-contained |
|--------|--------|
| Requires installed .NET runtime | Includes runtime |
| Smaller deployment output | Larger deployment output |
| Runtime updates can be managed centrally | Runtime is included with the app |
| Suitable when server runtime is maintained | Useful when you control the deployment package |

### Step 2: Install the required runtime on Arch Linux

For framework-dependent deployment, the target Linux server needs a compatible .NET runtime.

The precise installation method depends on the SDK/runtime version and available Arch packages. Check the installed versions\:

```bash
dotnet --info
dotnet --list-runtimes
```

For a self-contained deployment, a separate .NET runtime installation is not normally required.

### Step 3: Install Apache on Arch Linux

The textbook uses Ubuntu commands\:

```bash
sudo apt-get install apache2
```

That command does not work on Arch Linux.

The Arch Linux equivalent is\:

```bash
sudo pacman -S apache
```

Start and enable Apache\:

```bash
sudo systemctl enable --now httpd
```

Apache's Arch configuration is generally located under\:

```text
/etc/httpd/
```

The exact configuration files and module setup may differ from the textbook's Ubuntu paths.

### Step 4: Run the ASP.NET Core application

Move or copy the published files to a deployment directory.

For example\:

```bash
sudo mkdir -p /var/www/deploydemo
sudo cp -r ./publish/* /var/www/deploydemo/
```

Run the application\:

```bash
cd /var/www/deploydemo
dotnet DeployDemo.dll
```

By default, ASP.NET Core can listen on a configured local address and port.

For a simple test, you can explicitly configure a URL\:

```bash
ASPNETCORE_URLS=http://127.0.0.1:5000 dotnet DeployDemo.dll
```

Keep the application running while you test it.

### Step 5: Configure Apache as a reverse proxy

The textbook creates an Apache virtual host configuration to forward requests to Kestrel.

The basic idea is\:

```text
Browser
   |
   v
Apache :80
   |
   v
Kestrel :5000
   |
   v
ASP.NET Core application
```

A simplified Apache virtual host configuration looks like\:

```apache
<VirtualHost *:80>

    ServerName example.com

    ProxyPreserveHost On

    ProxyPass / http://127.0.0.1:5000/
    ProxyPassReverse / http://127.0.0.1:5000/

</VirtualHost>
```

This configuration tells Apache to forward incoming requests to Kestrel.

The actual Arch configuration also requires enabling the relevant proxy modules and including the virtual host configuration in Apache's active configuration.

For production, configure HTTPS, trusted forwarded headers and firewall rules appropriately. Do not expose Kestrel's internal port publicly unless there is a specific reason.

### Step 6: Create a systemd service

We don't want to manually execute `dotnet DeployDemo.dll` every time the server restarts.

Linux provides `systemd` to manage background services.

Create a service file\:

```bash
sudo nano /etc/systemd/system/deploydemo.service
```

Add\:

```ini
[Unit]
Description=ASP.NET Core Web Application
After=network.target

[Service]
WorkingDirectory=/var/www/deploydemo
ExecStart=/usr/bin/dotnet /var/www/deploydemo/DeployDemo.dll
Restart=always
RestartSec=10
Environment=ASPNETCORE_ENVIRONMENT=Production
Environment=ASPNETCORE_URLS=http://127.0.0.1:5000

[Install]
WantedBy=multi-user.target
```

Explanation\:

| Setting | Purpose |
|--------|--------|
| `Description` | Describes the service |
| `After` | Starts after network initialization |
| `WorkingDirectory` | Sets the application directory |
| `ExecStart` | Command used to run the application |
| `Restart=always` | Restarts the application when it stops |
| `RestartSec=10` | Waits 10 seconds before restarting |
| `Environment` | Sets environment variables |
| `WantedBy` | Defines the target used for automatic startup |

Enable and start the service\:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now deploydemo
```

Check its status\:

```bash
sudo systemctl status deploydemo
```

View logs\:

```bash
sudo journalctl -u deploydemo -f
```

Now the application can run as a managed background service.

**Important\:** The textbook's Linux deployment example uses Apache as a proxy and systemd to run the application. The same architecture can be implemented on Arch Linux, but the package names and configuration paths differ.

---

# 11\. Docker and Containerization

(Very important - 2082 exam question)

The reference textbook introduces Docker as a way to run ASP.NET Core applications inside containers.

## What is Docker?

Docker is a platform used to build, package and run applications inside containers.

A container packages an application together with the dependencies and configuration needed to run it.

For example, an ASP.NET Core application may require\:

- \.NET runtime.
- Application DLL files.
- Configuration files.
- Required libraries.
- Environment variables.

Docker helps package and run these components in a consistent environment.

### What is containerization?

Containerization is the process of packaging an application and its dependencies into a container so that it can run consistently across different environments.

For example, an application developed on your Arch Linux computer can be packaged into a Docker image and run on a Linux server with Docker installed.

## 12\. Important Docker concepts

The textbook introduces four important terms\:

1. Docker Image.
2. Container.
3. Registry.
4. Dockerfile.

### 12.1 Docker Image

A Docker image is a read-only template used to create containers.

It contains the filesystem layers and configuration required to run an application.

For example, an ASP.NET Core application image may contain\:

- \.NET runtime.
- Application files.
- Required dependencies.
- Startup command.

An image is like a prepared template.

### 12.2 Docker Container

A container is a running instance of a Docker image.

For example\:

- Image: `deploydemo`
- Container: A running instance created from `deploydemo`

You can create multiple containers from the same image.

Each container has its own isolated process environment and filesystem view, while sharing the host operating system's kernel.

### 12.3 Docker Registry

A Docker Registry is a service that stores and distributes Docker images.

The textbook discusses Docker Hub, a public registry.

[![Docker Hub Suffers a Data Breach, Asks Users to Reset Password](https://images.openai.com/static-rsc-4/uKbfaT8SDTjFw-2F2xu_GYl5KNXF7o3EQHzJI2o1W1zAmRHhhviUupgOcHdqKN7XxUWY92sn9Rse8VCDH0iiJKJzVo0iKiN8WBeXqhV7Ayb5vG9U-p4T0Z0xDQZ7OetlDbvvJQzYAK1CGlpIYQyL82srID95HwlvOvBF5GTXKf-Up371FKztlenVB-StsSqy?purpose=fullsize)](https://thehackernews.com/2019/04/docker-hub-data-breach.html)

**Docker Hub**

A popular registry where developers can upload, store and download container images.

Examples of other registries include GitHub Container Registry and cloud-provider registries.

### 12.4 Dockerfile

A Dockerfile is a text file containing instructions for building a Docker image.

For example, it specifies\:

- Which base image to use.
- Where the application files should be copied.
- Which command should run when the container starts.
- Which port the application listens on.

A simplified Dockerfile\:

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:10.0

WORKDIR /app

COPY publish/ .

ENTRYPOINT ["dotnet", "DeployDemo.dll"]
```

This example assumes the application has already been published for a compatible target and the corresponding runtime image is available. Use the matching .NET runtime image for your actual target framework.

## 13\. How Docker works

**Dockerfile**

Contains instructions for creating an image

**Docker Image**

Built from the Dockerfile

**Docker Container**

Running instance of the image

**Running ASP.NET Core Application**

A developer writes a Dockerfile, builds an image, and starts a container from that image.

## 14\. Traditional Virtual Machine vs Docker Container

This is one of the most important questions from the 2082 examination.

First, understand the difference between a virtual machine and a container.

### Traditional Virtual Machine (VM)

A virtual machine is a software-based computer that runs its own operating system on virtualized hardware.

A hypervisor manages the virtual machines and allocates hardware resources to them.

For example, one physical server can run\:

- VM 1: Ubuntu.
- VM 2: Windows Server.
- VM 3: Another Linux distribution.

Each VM has its own operating system kernel.

### Docker Container

A Docker container packages an application and its dependencies in an isolated environment.

Containers share the host operating system's kernel rather than each running a separate full guest operating system.

### Architecture comparison

**Traditional Virtual Machines**

**Physical Hardware**

**Hypervisor**

**VM 1**

Guest OS

---

Libraries

Application

**VM 2**

Guest OS

---

Libraries

Application

---

**Docker Containers**

**Physical Hardware**

**Host Operating System + Container Runtime**

**Container 1**

Application

Dependencies

**Container 2**

Application

Dependencies

Containers share the host kernel; VMs run separate guest operating systems.

### VM vs Docker comparison table

| Feature | Virtual Machine | Docker Container |
|--------|--------|--------|
| Operating system | Each VM has a guest OS | Shares host kernel |
| Size | Usually larger | Usually smaller |
| Startup | Usually slower | Usually faster |
| Resource usage | Generally higher | Generally lower |
| Isolation | Virtualized hardware and OS | OS-level isolation |
| Portability | Can be moved between compatible hypervisors | Images can run on compatible container runtimes |
| Management | Hypervisor and VM tools | Docker and container tools |
| Use case | Running separate operating systems | Packaging and running applications |

### Advantages of Docker containers

1. **Lightweight\:** Containers generally consume fewer resources than full VMs.
2. **Fast startup\:** Containers can start quickly.
3. **Portability\:** Images can be run on compatible environments.
4. **Isolation\:** Applications run in isolated environments.
5. **Consistency\:** Helps reduce differences between development and production environments.
6. **Scalability\:** Multiple container instances can be started when needed.
7. **Efficient deployment\:** Applications and dependencies are packaged together.

### Disadvantages of Docker containers

1. Container security needs proper configuration.
2. Containers share the host kernel, so they do not provide the same OS-level separation as full VMs.
3. Persistent storage and networking require configuration.
4. Managing many containers can become complex.
5. Containers are not automatically secure merely because they are isolated.

### When should we use VMs or containers?

- Use VMs when you need separate operating systems or stronger OS-level separation.
- Use containers when you want lightweight, repeatable application packaging and deployment.
- Containers can also run inside virtual machines.

**Exam-ready answer\:** A virtual machine includes a complete guest operating system, while a Docker container shares the host operating system's kernel and isolates the application and its dependencies. Therefore, containers are generally lighter and faster to start than traditional VMs.

## 15\. Practical: Run an ASP.NET Core application using Docker on Arch Linux

Let's connect the theory to your development environment.

### Step 1: Install Docker

On Arch Linux\:

```bash
sudo pacman -S docker
```

Start Docker\:

```bash
sudo systemctl enable --now docker
```

Check whether Docker is working\:

```bash
sudo docker version
```

You can also test it\:

```bash
sudo docker run hello-world
```

### Step 2: Create an ASP.NET Core project

```bash
dotnet new mvc -n DockerDemo
cd DockerDemo
```

Check the target framework in the `.csproj` file\:

```bash
cat DockerDemo.csproj
```

For example, it might contain\:

```xml
<TargetFramework>net10.0</TargetFramework>
```

Use the corresponding .NET SDK and runtime image tags in the Dockerfile.

### Step 3: Create a Dockerfile

Inside the project directory\:

```bash
code Dockerfile
```

For a project targeting .NET 10, use\:

```dockerfile
# Build stage
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build

WORKDIR /src

COPY . .

RUN dotnet restore

RUN dotnet publish -c Release -o /app/publish

# Runtime stage
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final

WORKDIR /app

COPY --from=build /app/publish .

ENV ASPNETCORE_HTTP_PORTS=8080

EXPOSE 8080

ENTRYPOINT ["dotnet", "DockerDemo.dll"]
```

If your project targets a different .NET version, change both image tags to match that version.

### Step 4: Build the Docker image

```bash
sudo docker build -t dockerdemo .
```

Explanation\:

- `docker build` builds an image.
- `-t dockerdemo` assigns the image name.
- `.` uses the current directory as the build context.

### Step 5: Run a container

```bash
sudo docker run -d \
  --name dockerdemo-container \
  -p 8080:8080 \
  dockerdemo
```

Explanation\:

| Option | Purpose |
|--------|--------|
| `-d` | Runs the container in the background |
| `--name` | Assigns a container name |
| `-p 8080:8080` | Maps host port 8080 to container port 8080 |
| `dockerdemo` | Image used to create the container |

### Step 6: Test the application

Open\:

```text
http://localhost:8080
```

You should see your ASP.NET Core MVC application.

You can inspect the running container\:

```bash
sudo docker ps
```

View logs\:

```bash
sudo docker logs dockerdemo-container
```

Stop the container\:

```bash
sudo docker stop dockerdemo-container
```

Remove it\:

```bash
sudo docker rm dockerdemo-container
```

Remove the image\:

```bash
sudo docker rmi dockerdemo
```

**Important practical note**

The user account must have permission to communicate with the Docker daemon. You can use `sudo` for the commands above. Adding your account to the `docker` group is convenient, but membership effectively grants root-level control of the machine, so only do that if you understand the security implications.

## 16\. Docker Compose

The textbook also introduces Docker Compose.

Docker Compose is a tool for defining and running applications that use multiple containers.

Imagine a web application that requires\:

- ASP.NET Core Web API.
- PostgreSQL database.
- Redis cache.

Instead of starting and configuring each container manually, Docker Compose allows you to define them together in a YAML file.

### Example architecture

**Docker Compose**

Manages the application services together

**Web API**

ASP.NET Core

**Database**

PostgreSQL

**Cache**

Redis

### Docker Compose example

A simplified `compose.yaml`\:

```yaml
services:
  web:
    build: .
    ports:
      - "8080:8080"
    depends_on:
      - database

  database:
    image: postgres:17
    environment:
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: examplepassword
      POSTGRES_DB: appdb
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

This defines two services\:

- `web`\: builds and runs your ASP.NET Core application.
- `database`\: runs PostgreSQL.

The named volume keeps database files outside the temporary container filesystem.

For real applications, do not store production passwords directly in a Compose file. Use secure secrets or environment-specific configuration.

Start the services\:

```bash
sudo docker compose up -d
```

Stop them\:

```bash
sudo docker compose down
```

**Remember\:** Dockerfile builds an image; Docker Compose defines and runs a group of services or containers.

---

# 17\. Deploying an ASP.NET Core application to Microsoft Azure

Microsoft Azure is a cloud computing platform provided by Microsoft.

It provides services for hosting applications, storing data, managing networks, databases and other cloud resources.

Instead of purchasing and maintaining your own physical server, you can use Azure's cloud infrastructure.

### Why deploy to Azure?

1. **Scalability\:** Resources can be increased or decreased according to demand.
2. **Availability\:** Cloud services can provide highly available infrastructure.
3. **Managed services\:** Azure manages much of the underlying infrastructure.
4. **Global access\:** Applications can be accessed over the internet.
5. **Integration\:** Supports databases, storage, monitoring and security services.

## 18\. Azure App Service

Azure App Service is a managed cloud service for hosting web applications and APIs.

It supports applications built using technologies such as ASP.NET Core, Node.js, Java and Python.

For example, you can publish your ASP.NET Core MVC application to Azure App Service without manually managing a physical web server.

### How Azure App Service works

**Developer**

Develops ASP.NET Core application

**Publish Application**

Deploys application files or a container image

**Azure App Service**

Runs the hosted web application

**Internet Users**

Access the application through its URL

## 19\. Important Azure concepts

The textbook's deployment procedure introduces several Azure resources.

### 19.1 Azure Subscription

An Azure subscription is an account-level container for accessing Azure services and managing billing and resource usage.

### 19.2 Resource Group

A resource group is a logical container for related Azure resources.

For example, a college application may have\:

- Azure App Service.
- Azure SQL Database.
- Storage Account.
- Application Insights.

These resources can be organized inside one resource group.

### 19.3 App Service Plan

An App Service Plan defines the hosting resources and pricing tier used by an App Service.

It determines aspects such as\:

- Computing resources.
- Available features.
- Scaling capabilities.
- Pricing.

### 19.4 Azure SQL Database

Azure SQL Database is a managed relational database service based on Microsoft SQL Server technology.

An ASP.NET Core application can connect to it using Entity Framework Core or ADO.NET.

### 19.5 Deployment

Deployment transfers the application to the cloud environment so that users can access it.

The textbook demonstrates publishing an application to Azure App Service and adding an Azure SQL Database dependency.

## 20\. Textbook approach: Publish to Azure App Service

The reference book demonstrates publishing through Microsoft Visual Studio.

Its steps are\:

1. Select the ASP.NET Core project.
2. Choose Publish.
3. Select Azure as the target.
4. Select Azure App Service.
5. Choose Windows or Linux hosting.
6. Create a new App Service or select an existing one.
7. Select the subscription, resource group and hosting plan.
8. Finish the publishing process.
9. The application is deployed and becomes accessible through its Azure URL.

The textbook also demonstrates configuring an Azure SQL Database dependency.

**Important\:** These screenshots show the older Visual Studio publishing workflow. You use Arch Linux and VS Code, so the following is the CLI/portal-oriented equivalent.

## 21\. Modern approach: Deploy using Azure CLI

You can use the Azure CLI from your Arch Linux terminal.

First, install Azure CLI using an available Arch package or Microsoft's supported installation method for your environment.

Check\:

```bash
az version
```

Sign in\:

```bash
az login
```

This opens an authentication flow for your Azure account.

### Step 1: Publish the application

Inside your ASP.NET Core project\:

```bash
dotnet publish -c Release -o ./publish
```

This creates the files that need to be deployed.

### Step 2: Create Azure resources

The Azure resources you generally need include\:

- A resource group.
- An App Service Plan.
- A Web App.

These can be created through the Azure Portal or Azure CLI.

For example, the CLI workflow is conceptually\:

```bash
az group create \
  --name MyResourceGroup \
  --location <azure-region>
```

Create an App Service Plan\:

```bash
az appservice plan create \
  --name MyAppPlan \
  --resource-group MyResourceGroup \
  --sku B1 \
  --is-linux
```

Create a Web App\:

```bash
az webapp create \
  --resource-group MyResourceGroup \
  --plan MyAppPlan \
  --name <globally-unique-app-name> \
  --runtime "DOTNETCORE:10.0"
```

The runtime identifier must be supported by the selected App Service environment. Choose a compatible runtime for your project's target framework.

### Step 3: Deploy the application

One convenient Azure CLI workflow for deploying a local application is\:

```bash
az webapp up \
  --name <globally-unique-app-name> \
  --resource-group MyResourceGroup \
  --plan MyAppPlan \
  --os-type Linux
```

This command can create or update the required App Service resources and deploy the application from the current directory.

For an already-created Web App, deployment methods include ZIP deployment and container-image deployment. The exact method depends on your application and hosting configuration.

### Step 4: Access the application

The application is available through a URL similar to\:

```text
https://<app-name>.azurewebsites.net
```

The exact hostname is based on the Web App name.

### Step 5: Add a database

The textbook demonstrates connecting Azure App Service with Azure SQL Database.

The general steps are\:

1. Create an Azure SQL Database.
2. Configure the SQL Server firewall and network access.
3. Configure the connection string in App Service settings.
4. Configure the ASP.NET Core application to use that connection string.
5. Apply the required database schema or migrations.
6. Test the deployed application.

**Security note\:** Do not hardcode production database passwords in source code or commit them to GitHub. Store secrets in secure configuration, such as Azure App Service settings or Azure Key Vault.

## 22\. VM, Docker and Azure - how they relate

These concepts are related but serve different purposes.

| Technology | Main purpose |
|--------|--------|
| Virtual Machine | Provides a virtual computer with its own guest OS |
| Docker | Packages and runs applications in containers |
| Kestrel | Runs and serves ASP.NET Core applications |
| IIS | Windows web server and ASP.NET Core hosting integration |
| Nginx | Web server and reverse proxy |
| Apache | Web server and reverse proxy |
| Azure App Service | Managed cloud hosting service |
| Azure VM | Cloud-based virtual machine |

For example, you could run Docker containers on an Azure VM, or deploy a container image to Azure App Service.

---

# 23\. Unit 9 - Examination preparation

## Important definitions to memorize

| Term | Exam-ready definition |
|--------|--------|
| Hosting | Making a web application available on a server |
| Deployment | Publishing or installing an application into a target environment |
| Web Server | Software that receives HTTP requests and returns HTTP responses |
| Kestrel | Cross-platform web server included with ASP.NET Core |
| IIS | Microsoft's Windows web server |
| Apache | Open-source, cross-platform web server |
| Nginx | High-performance web server and reverse proxy |
| Reverse Proxy | Server that receives requests and forwards them to backend servers |
| In-process Hosting | Hosting ASP.NET Core inside the IIS worker process |
| Out-of-process Hosting | Running the application in a separate process, commonly with Kestrel behind IIS |
| ASP.NET Core Module | Native IIS module that hosts or forwards requests to ASP.NET Core applications |
| Docker Image | Read-only template used to create containers |
| Docker Container | Running instance of an image |
| Dockerfile | Text file containing instructions to build an image |
| Docker Registry | Repository service for storing and distributing images |
| Docker Compose | Tool for defining and running multi-container applications |
| Azure App Service | Managed cloud service for hosting web applications and APIs |
| Resource Group | Logical container for related Azure resources |

## Important short-answer questions

1. What is a web server?
2. Define hosting and deployment.
3. What is IIS?
4. What is Apache?
5. What is Nginx?
6. What is Kestrel?
7. What is a reverse proxy?
8. What are the two hosting models in ASP.NET Core?
9. What is the ASP.NET Core Module?
10. Define Docker.
11. What is a Docker image?
12. What is a Docker container?
13. What is a Dockerfile?
14. What is Docker Compose?
15. What is a container registry?
16. What is Azure App Service?
17. What is an Azure Resource Group?
18. What is an Azure App Service Plan?

## Important long-answer questions

1. Explain the different web servers used for hosting ASP.NET Core applications.
2. Explain Kestrel and how it works with a reverse proxy.
3. Explain in-process and out-of-process hosting models with diagrams.
4. Explain the role of the ASP.NET Core Module.
5. Explain the steps involved in deploying ASP.NET Core applications on Linux.
6. Explain Docker and containerization.
7. Differentiate traditional virtual machines and Docker containers.
8. Explain Docker images, containers, registries and Dockerfiles.
9. Explain Docker Compose and its importance in multi-container applications.
10. Explain the process of publishing an ASP.NET Core application to Azure App Service.

## Important practical questions

**Q1. Publish an ASP.NET Core application.**

```bash
dotnet publish -c Release -o ./publish
```

**Q2. Build a Docker image.**

```bash
docker build -t myapp .
```

**Q3. Run a Docker container.**

```bash
docker run -d -p 8080:8080 myapp
```

**Q4. Run a multi-container application.**

```bash
docker compose up -d
```

**Q5. Stop a Docker Compose application.**

```bash
docker compose down
```

---

# 24\. Final Unit 9 revision sheet

**Unit 9 - Hosting and Deployment** (Completed)

Hosting and deployment

Web servers and ports

IIS, Apache and Nginx

Kestrel

Reverse proxy

In-process hosting

Out-of-process hosting

ASP.NET Core Module

Publishing on Linux

Docker and containerization

Images, containers and registries

Dockerfile and Docker Compose

VM vs Docker container

Azure App Service

Azure SQL Database and resource groups

# 25\. Your complete syllabus progress

(All 9 units completed)

| Unit | Topic | Status |
|--------|--------|--------|
| 1 | Language Preliminaries | (Complete) |
| 2 | Introduction to ASP.NET | (Complete) |
| 3 | HTTP and ASP.NET Core | (Complete) |
| 4 | Creating ASP.NET Core MVC Applications | (Complete) |
| 5 | Working with Database | (Complete) |
| 6 | State Management | (Complete) |
| 7 | Client-side Development | (Complete) |
| 8 | Securing ASP.NET Core Applications | (Complete) |
| 9 | Hosting and Deploying ASP.NET Core Applications | (Complete) |

**Now the full syllabus has been covered.** The next stage should be examination revision rather than starting another unit.

I recommend starting with the **2082 new-course question paper**, solving it question by question, and then using the 2078, 2079 and 2081 papers to identify repeated concepts. We should give extra practice to programming questions, particularly ADO.NET, JSON, lambda expressions, async/await, jQuery validation, query strings and hidden fields, and the security and Docker questions.**Next step\:** We'll begin a full 2082 past-paper revision, answering each question in exam-ready format with explanations and complete code wherever required.



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)
