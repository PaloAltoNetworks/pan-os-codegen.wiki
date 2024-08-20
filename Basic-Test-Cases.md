### address_objects

- can create 100 objects
- can delete 50th object without 

panos_security_policy -> we need to make sure if the device has any existing rules they are getting deleted
panos_security_policy_rules -> need to make sure we are not touching any existing rules on the device


DELETE testing
- 10.1.5 <> 10.1.8 (BUG: PANOS can't delete multiple objects in a single XPATH)



PANGO
- procedural testing
   unit test for each namespace (address, service, tag)
   end-to-end tests (perhaps easier to push this to the provider testing)
       full test case
           1. create 100 address objects
           2. create 10 rules, associate the 100 address objects
           3. create 10 tags and assign them to rules and address objects
           4. 

Terraform provider
- test against the spec
- test for terraform state behaviour
  eg. 
    1. does removing a rule from the middle of the rule set going to cause deletion and recreation of the rules)
    2. does removing an address object from the map of address objects cause state problems 


Terraform Modules
- Test each child module (addresses, rules, services, etc)
- Test end-to-end /examples (basic, VPN)
   basic (address objects, service, tags, and associate them with a rule)
   VPN (create interface, IKE profiles, IPSEC profiles,  
