There are a variety of employees. These are current veterinarians, stable hands, and trainers. Employees are randomly generated with a range of talents. The properties of each employee are defined in employees.json. This file has the following structure.

  "veterinarian": {  # Name of the employee type
    "name": "vet",  # How the employee should be referred to in messages or displays
    "plural_name": "vets",  # [Optional] The plural name. If missing, will pluralize with "s".
    "bonuses": {  # Benefits that this type of employee provides.
      "heal_rate": {  # Name of the benefit.
        "name": "heal rate",  # Name of the benefit.
        "levels": [-0.3, -0.2, -0.1, 0, 0.1, 0.2, 0.3, 0.4, 0.6, 0.8],  # How much of this benefit the employee provides for a give level of skill
        "horses_per": 5  # How many horses an employee can affect with this skill.
      },
      "major_injury_reduction": {
        "name": "injury reduction",
        "levels": [0, 0, 0, 0, 0.1, 0.2, 0.3, 0.4, 0.5],
        "horses_per": 5
      }
    }
  }

During generation, each employee receives a normally distributed number of skill points which are randomly allocated among their skills. To explain how skills are typically used consider the example of heal rate. The owner has 10 horses and 4 vets. Each vet can work on 5 horses (set by the "horses_per" value) and so only the two vets with the highest heal_rate are considered. Each horse will be additionally healed by the average of these two vets' heal_rate. If the owner in this example had only one vet, the heal rate would be calculated as if there were a second vet with heal_rate 0.