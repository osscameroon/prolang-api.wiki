# Prolang API Specification

## Models
**YearCategory**
  - id: string
  - name: string; unique

**Author**
  - id: string
  - name: string; unique
  - dateOfBirth?: Date
  - country?: string
  - link?: string
  - picture?: string

**Language**
  - id: string
  - yearCategory: YearCategory
  - year: number
  - name: string;
  - author: string;
  - predecessors: string[];

**Request Log**
  - id: string
  - type: string (rest | graphql)
  - endpoint: string
  - ip: string
  - succeed: boolean

Note: All the models have the field `createdAt` and `updatedAt`


