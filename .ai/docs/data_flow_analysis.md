# Data Flow Analysis

## Data Models Overview

### Article Entity
The `Article` entity represents the articles in the system. It includes the following fields:
- `id`: Primary key, auto-generated.
- `title`: Title of the article.
- `post`: Content of the article.
- `createdAt`: Timestamp for when the article was created.
- `updatedAt`: Timestamp for when the article was last updated.
- `author`: Relation to the `User` entity, representing the author of the article.

```typescript
@Entity('articles')
export class Article {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  title: string;

  @Column()
  post: string;

  @CreateDateColumn({ name: 'createdAt' })
  createdAt: Date;

  @UpdateDateColumn({ name: 'updatedAt' })
  updatedAt: Date;

  @ManyToOne(() => User, (user) => user.articles, {
    eager: true,
  })
  author: User;
}
```

### User Entity
The `User` entity represents the users in the system. It includes:
- `id`: Primary key, auto-generated.
- `name`: Name of the user.
- `username`: Unique username for the user.
- `password`: User's password.
- `roles`: Array of roles assigned to the user.
- `isAccountDisabled`: Boolean indicating if the account is disabled.
- `email`: Unique email for the user.
- `createdAt`: Timestamp for when the user was created.
- `updatedAt`: Timestamp for when the user was last updated.

```typescript
@Entity('users')
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ length: 100 })
  name: string;

  @Column()
  password: string;

  @Unique('username', ['username'])
  @Column({ length: 200 })
  username: string;

  @Column('simple-array')
  roles: string[];

  @Column()
  isAccountDisabled: boolean;

  @Unique('email', ['email'])
  @Column({ length: 200 })
  email: string;

  @CreateDateColumn({ name: 'createdAt', nullable: true })
  createdAt: Date;

  @UpdateDateColumn({ name: 'updatedAt', nullable: true })
  updatedAt: Date;

  @OneToMany(() => Article, (article) => article.author)
  articles: Article[];
}
```

## Data Transformation Map

### DTOs (Data Transfer Objects)
- **CreateArticleInput**: Used for creating new articles. Validates that `title` and `post` are not empty strings.
- **UpdateArticleInput**: Used for updating existing articles. Both fields are optional but must be strings if provided.
- **ArticleOutput**: Represents the output format for articles, including the author information.

```typescript
export class CreateArticleInput {
  @ApiProperty()
  @IsNotEmpty()
  @IsString()
  title: string;

  @ApiProperty()
  @IsNotEmpty()
  @IsString()
  post: string;
}

export class ArticleOutput {
  @Expose()
  @ApiProperty()
  id: number;

  @Expose()
  @ApiProperty()
  title: string;

  @Expose()
  @ApiProperty()
  post: string;

  @Expose()
  @ApiProperty()
  createdAt: Date;

  @Expose()
  @ApiProperty()
  updatedAt: Date;

  @Expose()
  @Type(() => AuthorOutput)
  @ApiProperty()
  author: AuthorOutput;
}
```

### User DTOs
- **CreateUserInput**: Used for user registration, validating fields like `username`, `password`, and `email`.
- **UserOutput**: Represents the output format for user data.

```typescript
export class CreateUserInput {
  @ApiProperty()
  @IsNotEmpty()
  @Length(6, 100)
  @IsAlphanumeric()
  username: string;

  @ApiProperty()
  @IsNotEmpty()
  @IsString()
  @Length(6, 100)
  password: string;

  @ApiProperty()
  @IsNotEmpty()
  @IsEmail()
  @MaxLength(100)
  email: string;
}

export class UserOutput {
  @Expose()
  @ApiProperty()
  id: number;

  @Expose()
  @ApiProperty()
  name: string;

  @Expose()
  @ApiProperty()
  username: string;

  @Expose()
  @ApiProperty()
  email: string;
}
```

## Storage Interactions

### Repositories
- **UserRepository**: Extends TypeORM's `Repository` for the `User` entity, providing methods to interact with the user data.
- **ArticleRepository**: Extends TypeORM's `Repository` for the `Article` entity, providing methods to interact with the article data.

```typescript
@Injectable()
export class UserRepository extends Repository<User> {
  async getById(id: number): Promise<User> {
    const user = await this.findOne({ where: { id } });
    if (!user) {
      throw new NotFoundException();
    }
    return user;
  }
}

@Injectable()
export class ArticleRepository extends Repository<Article> {
  async getById(id: number): Promise<Article> {
    const article = await this.findOne({ where: { id } });
    if (!article) {
      throw new NotFoundException();
    }
    return article;
  }
}
```

## Validation Mechanisms

The application uses `class-validator` for validating incoming data. Each DTO has decorators that enforce rules on the properties, ensuring that the data meets the required criteria before being processed.

## State Management Analysis

The application follows a monolithic architecture, where state management is handled through the database (PostgreSQL) and in-memory state is managed through service classes. Each service class is responsible for business logic and interacts with the repositories to fetch or manipulate data.

## Serialization Processes

The application uses `class-transformer` to serialize and deserialize data between DTOs and entities. This allows for transforming plain objects into class instances and vice versa, ensuring that the data conforms to the expected structure.

## Data Lifecycle Diagrams

1. **User Registration**: User submits registration data -> Data validated via `CreateUserInput` -> Data transformed to `User` entity -> Stored in the database via `UserRepository`.
2. **Article Creation**: User submits article data -> Data validated via `CreateArticleInput` -> Data transformed to `Article` entity -> Stored in the database via `ArticleRepository`.