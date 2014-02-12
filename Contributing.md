MOOSE is definitely a collaborative effort and we always welcome contributions!  When contributing to MOOSE you need to keep in mind that hundreds of people are depending on this code to do their jobs every day.  Because of that we have specific policies, procedures and automated processes in place to maintain high code quality while allowing many changes to flow into the code daily.

1. When modifying or adding to MOOSE you need to follow the strict [[Coding Guidelines]].  These guidelines ensure a common look and feel to all of the code in MOOSE allowing developers to seamlessly move between sections of code and giving users a consistent interface.

2. Every modification to MOOSE _must_ reference an issue number.  This means that every commit that flows into MOOSE must have a #NNNN (where NNNN are the numbers for an issue such as #1234) present in the commit message.  Further, every Pull Request also needs to reference an issue number in both its title and description.  This achieves multiple purposes:
  * Each change is made for a _reason_
  * Who changed the code, why it was changed and how it was changed are all automatically intertwined providing record keeping that allows for backtracking when something goes wrong.
  * In the future when a piece of code needs to change it's easy to look back and understand why the current code exists and what goals it was trying to achieve.

Any commit not referencing an issue will be rejected by the testing system and will be removed from the history of the 'devel' branch.  Any pull request not referencing a ticket will receive comments asking for the submitted to edit the pull request to add references to an issue.

[[images/github_moose_contribution.png]]