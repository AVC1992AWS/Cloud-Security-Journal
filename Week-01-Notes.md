# Week 1 Notes

**Date:** December 21, 2026

Today I learned IAM (Identity and Access Management) in AWS. IAM controls who can access an AWS account and what they can do. 

- The root user has unrestricted access, so it should be locked down with MFA (Multi-Factor Authentication) and not used for daily work
  
- Permissions are defined in policies. A policy can be attached directly to a user, or to a group so every user in the group gets those permissions.

  
- Inline Policies are embedded in one specific identity. Managed policies are standalone and reusable
