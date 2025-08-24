# ライブラリドキュメント

## 概要

このプロジェクトで使用している主要なライブラリに関するドキュメントです。

## 型定義パッケージ

### インストール済みの型定義

- `@types/react-dropzone`: React Dropzoneの型定義
- `@types/html2canvas`: html2canvasの型定義

### 型定義の内蔵ライブラリ

- `zustand`: TypeScriptにネイティブ対応（型定義パッケージ不要）
- `reactflow`: TypeScriptにネイティブ対応（型定義パッケージ不要）

## 使用ライブラリ

### 1. Zustand

**概要**: 軽量な状態管理ライブラリ

**特徴**:

- 軽量でシンプルなAPI
- ReactのContext APIに依存しない
- TypeScriptにネイティブ対応
- 自動的なサブスクリプション管理

**主な用途**:

- アプリケーション全体の状態管理
- 家系図データの状態管理
- ユーザー設定の保存

**基本的な使用例**:

```typescript
import { create } from "zustand";

interface FamilyTreeState {
  familyData: FamilyMember[];
  addMember: (member: FamilyMember) => void;
  updateMember: (id: string, updates: Partial<FamilyMember>) => void;
  removeMember: (id: string) => void;
}

const useFamilyTreeStore = create<FamilyTreeState>((set) => ({
  familyData: [],
  addMember: (member) =>
    set((state) => ({
      familyData: [...state.familyData, member],
    })),
  updateMember: (id, updates) =>
    set((state) => ({
      familyData: state.familyData.map((member) =>
        member.id === id ? { ...member, ...updates } : member
      ),
    })),
  removeMember: (id) =>
    set((state) => ({
      familyData: state.familyData.filter((member) => member.id !== id),
    })),
}));
```

**インストール**:

```bash
npm install zustand
```

**型定義**:

- TypeScriptにネイティブ対応
- 型定義パッケージのインストール不要

---

### 2. React Flow

**概要**: インタラクティブなノードベースのグラフとフローを構築するためのライブラリ

**特徴**:

- ドラッグ＆ドロップでノードを配置可能
- エッジ接続の可視化
- リアルタイムでのインタラクション
- カスタマイズ可能なノードとエッジ
- レスポンシブデザイン対応

**主な用途**:

- 家系図の可視化
- 家族メンバー間の関係性の表示
- インタラクティブな家系図操作

**基本的な使用例**:

```typescript
import ReactFlow, {
  Controls,
  Background,
  useNodesState,
  useEdgesState,
  addEdge,
  Connection,
  Edge,
  Node,
  NodeTypes,
  EdgeTypes,
} from 'reactflow'

import 'reactflow/dist/style.css'

const initialNodes: Node[] = [
  {
    id: '1',
    type: 'default',
    position: { x: 0, y: 0 },
    data: { label: '祖父' },
  },
  {
    id: '2',
    type: 'default',
    position: { x: 100, y: 100 },
    data: { label: '父' },
  },
]

const initialEdges: Edge[] = [
  {
    id: 'e1-2',
    source: '1',
    target: '2',
    animated: true,
  },
]

const FamilyTreeFlow = () => {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes)
  const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges)

  const onConnect = (params: Connection) =>
    setEdges((eds) => addEdge(params, eds))

  return (
    <ReactFlow
      nodes={nodes}
      edges={edges}
      onNodesChange={onNodesChange}
      onEdgesChange={onEdgesChange}
      onConnect={onConnect}
      fitView
    >
      <Controls />
      <Background />
    </ReactFlow>
  )
}
```

**インストール**:

```bash
npm install reactflow
```

**型定義**:

- TypeScriptにネイティブ対応
- 型定義パッケージのインストール不要

---

### 3. React Dropzone

**概要**: ドラッグ＆ドロップ用のReactコンポーネント

**特徴**:

- シンプルなAPI
- カスタマイズ可能なUI
- 複数ファイルのドラッグ＆ドロップ対応
- ファイルタイプのバリデーション
- プレビュー機能

**主な用途**:

- 家族写真のアップロード
- ドキュメントファイルの取り込み
- アバター画像の設定

**基本的な使用例**:

```typescript
import { useDropzone } from 'react-dropzone'

const ImageUpload = () => {
  const onDrop = (acceptedFiles: File[]) => {
    acceptedFiles.forEach((file) => {
      const reader = new FileReader()

      reader.onabort = () => console.log('ファイルの読み込みが中止されました')
      reader.onerror = () => console.log('ファイルの読み込み中にエラーが発生しました')
      reader.onload = () => {
        const binaryStr = reader.result
        // 画像処理やアップロード処理
        console.log('ファイル読み込み完了:', binaryStr)
      }
      reader.readAsDataURL(file)
    })
  }

  const { getRootProps, getInputProps, isDragActive } = useDropzone({
    onDrop,
    accept: {
      'image/*': ['.jpeg', '.jpg', '.png', '.gif']
    },
    maxFiles: 5,
    maxSize: 5 * 1024 * 1024, // 5MB
  })

  return (
    <div {...getRootProps()} className={`border-2 border-dashed p-8 text-center cursor-pointer ${
      isDragActive ? 'border-blue-500 bg-blue-50' : 'border-gray-300'
    }`}>
      <input {...getInputProps()} />
      {isDragActive ? (
        <p>ファイルをここにドロップしてください...</p>
      ) : (
        <p>画像ファイルをドラッグ＆ドロップするか、クリックして選択してください</p>
      )}
    </div>
  )
}
```

**インストール**:

```bash
npm install react-dropzone
```

**型定義**:

- `@types/react-dropzone` パッケージが必要
- TypeScriptサポートが提供される

---

### 4. html2canvas

**概要**: HTML要素をキャンバスに変換し、画像として保存するライブラリ

**特徴**:

- DOM要素を画像に変換
- CSSスタイルの保持
- SVG要素のサポート
- 非同期処理対応

**主な用途**:

- 家系図の印刷用画像生成
- 画面キャプチャ機能
- レポート作成

**基本的な使用例**:

```typescript
import html2canvas from "html2canvas";

const exportFamilyTree = async (elementId: string) => {
  try {
    const element = document.getElementById(elementId);
    if (!element) {
      throw new Error("要素が見つかりません");
    }

    const canvas = await html2canvas(element, {
      scale: 2, // 高解像度で出力
      useCORS: true, // クロスオリジンリソース対応
      allowTaint: true,
      backgroundColor: "#ffffff",
    });

    // 画像としてダウンロード
    const link = document.createElement("a");
    link.download = "family-tree.png";
    link.href = canvas.toDataURL("image/png");
    link.click();

    // またはBase64形式で取得
    const imageData = canvas.toDataURL("image/png");
    console.log("画像データ:", imageData);

    return imageData;
  } catch (error) {
    console.error("画像生成に失敗しました:", error);
    throw error;
  }
};

// 使用例
const handleExport = async () => {
  try {
    await exportFamilyTree("family-tree-container");
    alert("家系図が正常にエクスポートされました");
  } catch (error) {
    alert("エクスポートに失敗しました");
  }
};
```

**インストール**:

```bash
npm install html2canvas
```

**型定義**:

- `@types/html2canvas` パッケージが必要
- TypeScriptサポートが提供される

---

## 依存関係

### 関連パッケージ

- **React 19.1.1**: UIコンポーネントの基盤
- **TypeScript**: 型安全な開発
- **Tailwind CSS**: スタイルリング

### 開発環境

- **Vite**: ビルドツール
- **ESLint**: コード品質チェック
- **Prettier**: コードフォーマッタ

## 注意事項

1. **React Flow**:
   - CSSファイルのインポートが必要: `import 'reactflow/dist/style.css'`
   - 大規模なグラフではパフォーマンスに注意

2. **html2canvas**:
   - クロスオリジン画像には`useCORS: true`オプションが必要
   - 複雑なCSSスタイルでは変換結果が崩れる可能性あり

3. **React Dropzone**:
   - ファイルサイズやタイプのバリデーションを実装すること
   - モバイル環境での動作確認を推奨

4. **Zustand**:
   - 非同期処理は`create`関数内で直接実行可能
   - 選択的サブスクリプションでパフォーマンス最適化
