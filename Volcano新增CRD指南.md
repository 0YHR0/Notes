# Volcano开源仓库新增CRD

volcano主仓：https://github.com/volcano-sh/volcano

volcano apis：https://github.com/volcano-sh/apis



### 1. 仓库逻辑关系

volcano 主仓会引用volcano api作为二方库，使用generate-yaml来生成相应的CRD yaml，所以我们需要先改动api仓库



### 2. Volcano API仓库改动

在pkg下定义需要新增api的`types.go`, `register.go`, `doc.go`:

#### pkg/apis/shard/v1alpha1/types.go 定义 CRD 结构

`types.go` 文件是 CRD 的**骨架**，它定义了资源的数据结构（即 `NodeShard` 对象的规范和状态）。

- **`NodeShard` struct (Custom Resource)**: 这是自定义资源本身。
  - 它包含标准的 Kubernetes `TypeMeta` 和 `ObjectMeta`。
  - 它包含 `Spec` (期望状态) 和 `Status` (当前状态) 字段。
  - **Kubernetes Code Generation Markers**: 文件开头的注释 (`// +genclient`, `// +k8s:deepcopy-gen:interfaces=...`, `// +kubebuilder:...`) 告知工具链如何生成客户端代码、深拷贝函数以及 Kubebuilder/Controller Runtime 所需的 CRD 清单和文档。
    - `+genclient`: 必写，作用是客户端生成: 告诉 client-gen 工具为该类型（NodeShard）生成一个标准的 Kubernetes Go 客户端接口和实现。
    - `+genclient:nonNamespaced`: 表明这个 CRD 是**集群范围**（Cluster-scoped）的，而不是命名空间范围的。
    - `+k8s:deepcopy-gen:interfaces=k8s.io/apimachinery/pkg/runtime.Object`: 必写，作用是接口实现: 确保生成的深拷贝代码包含 runtime.Object 接口的实现
    - `+kubebuilder:object:root=true`：必写，告诉 Kubebuilder 这是一个自定义资源的根对象，用于生成 CRD YAML 清单
    - `+kubebuilder:resource:path=nodeshards,scope=Cluster,shortName=nsh`: 必写，定义了 CRD 的 RESTful 路径、它是集群范围的，以及一个简写名 `nsh`。
    - `+kubebuilder:printcolumn:name="..."`: 建议写，作用是自定义打印列: 定义使用 kubectl get nodeshards 命令时，在默认输出中显示的附加列。

```go
package v1alpha1

import (
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
)

// +genclient
// +genclient:nonNamespaced
// +k8s:deepcopy-gen:interfaces=k8s.io/apimachinery/pkg/runtime.Object

// NodeShard is a collection of nodes dedicated to a specific scheduler
// +kubebuilder:object:root=true
// +kubebuilder:resource:path=nodeshards,scope=Cluster,shortName=nsh
// +kubebuilder:printcolumn:name="SCHEDULER",type=string,JSONPath=`.spec.schedulerName`
// +kubebuilder:printcolumn:name="AGE",type=date,JSONPath=`.metadata.creationTimestamp`
type NodeShard struct {
	metav1.TypeMeta `json:",inline"`
	// Standard object's metadata.
	// +optional
	metav1.ObjectMeta `json:"metadata,omitempty"`

	// Specification of the desired behavior of the NodeShard.
	// +optional
	Spec NodeShardSpec `json:"spec,omitempty"`

	// Status represents the current information about a NodeShard.
	// This data may not be up to date.
	// +optional
	Status NodeShardStatus `json:"status,omitempty"`
}

// NodeShardSpec represents the template of a NodeShard.
type NodeShardSpec struct {
	// SchedulerName indicates which scheduler should handle this NodeShard.
	// Required.
	SchedulerName string `json:"schedulerName"`

	// NodesDesired defines the list of nodes desired to be included in this NodeShard.
	// Required.
	NodesDesired []string `json:"nodesDesired"`
}

// NodeShardStatus represents the current state of a NodeShard.
type NodeShardStatus struct {
	// LastUpdateTime is the last time the status was updated.
	// +optional
	LastUpdateTime metav1.Time `json:"lastUpdateTime,omitempty"`

	// NodesInUse is the list of nodes currently in use by the NodeShard.
	// +optional
	NodesInUse []string `json:"nodesInUse,omitempty"`

	// NodesToRemove is the list of nodes preparing to be removed from the NodeShard.
	// +optional
	NodesToRemove []string `json:"nodesToRemove,omitempty"`

	// NodesToAdd is the list of nodes preparing to be added to the NodeShard.
	// +optional
	NodesToAdd []string `json:"nodesToAdd,omitempty"`
}

// +k8s:deepcopy-gen:interfaces=k8s.io/apimachinery/pkg/runtime.Object

// NodeShardList is a collection of NodeShard.
type NodeShardList struct {
	metav1.TypeMeta `json:",inline"`
	// Standard list metadata
	// +optional
	metav1.ListMeta `json:"metadata,omitempty"`

	// Items is the list of NodeShard
	Items []NodeShard `json:"items"`
}
```



#### pkg/apis/shard/v1alpha1/register.go 注册 API 组和类型

`register.go` 文件负责将定义的 Go 类型（`NodeShard` 和 `NodeShardList`）注册到 Kubernetes 的 **Scheme**（类型系统）中，使其能够被 API Server 识别、编解码和处理。

- **`SchemeGroupVersion`**: 定义了API 组版本。
  - `Group: shard.GroupName` (例如 `shard.volcano.sh`)。
  - `Version: "v1alpha1"`。
- **`SchemeBuilder`**: 用于构建和管理 `runtime.Scheme` 的工具。
- **`AddToScheme`**: 一个函数指针，允许其他包方便地将此 API 组的类型添加到它们的 `Scheme` 中。
- **`addKnownTypes` function**: 这是核心注册逻辑。
  - `scheme.AddKnownTypes(SchemeGroupVersion, ...)`: 将 `NodeShard` 和 `NodeShardList` 这两个 Go 结构体注册到 `v1alpha1` 版本下。
  - `metav1.AddToGroupVersion(scheme, SchemeGroupVersion)`: 注册标准的元数据类型（如 `ListOptions`），以便对该组资源进行操作。
- **`Resource` function**: 一个实用函数，用于根据资源名称生成一个 GroupResource 对象，方便其他组件引用。

```go
package v1alpha1

import (
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/apimachinery/pkg/runtime"
	"k8s.io/apimachinery/pkg/runtime/schema"
	"volcano.sh/apis/pkg/apis/shard"
)

// SchemeGroupVersion is the group version used to register these objects.
var SchemeGroupVersion = schema.GroupVersion{Group: shard.GroupName, Version: "v1alpha1"}

var (
	SchemeBuilder      = runtime.NewSchemeBuilder(addKnownTypes)
	localSchemeBuilder = &SchemeBuilder
	AddToScheme        = SchemeBuilder.AddToScheme
)

// Resource takes an unqualified resource and returns a Group qualified GroupResource.
func Resource(resource string) schema.GroupResource {
	return SchemeGroupVersion.WithResource(resource).GroupResource()
}

// addKnownTypes adds the set of types defined in this package to the supplied scheme.
func addKnownTypes(scheme *runtime.Scheme) error {
	scheme.AddKnownTypes(SchemeGroupVersion,
		&NodeShard{},
		&NodeShardList{},
	)

	// Register the type in the scheme
	metav1.AddToGroupVersion(scheme, SchemeGroupVersion)

	return nil
}
```



#### pkg/apis/shard/v1alpha1/doc.go 包级别的元数据和代码生成

`doc.go` 文件是一个特殊的 Go 文件，它提供了关于整个包（`v1alpha1`）的文档，更重要的是，它包含了用于**代码生成**的包级别标记。

- **Code Generation Markers**: 文件开头的注释告知工具链如何为整个包生成代码。
  - `+k8s:deepcopy-gen=package`: 指示工具为包中的所有类型生成深拷贝方法。
  - `+k8s:conversion-gen=volcano.sh/apis/pkg/apis/shard`: 用于生成不同版本（如 `v1alpha1` 到 `v1beta1`）之间的类型转换逻辑（如果存在）。
  - `+k8s:defaulter-gen=TypeMeta`: 用于生成设置默认值的函数。
  - `+groupName=shard.volcano.sh`: 定义了该 API 组的完整名称，这对于 Kubebuilder 或其他工具生成 CRD YAML 文件是**很重要**的。

```go
// Package v1alpha1 is the v1alpha1 version of the NodeShard API.
// +k8s:deepcopy-gen=package
// +k8s:conversion-gen=volcano.sh/apis/pkg/apis/shard
// +k8s:defaulter-gen=TypeMeta
// +groupName=shard.volcano.sh
package v1alpha1
```



#### pkg/apis/shard/register.go 为了更规范，可以把groupName相关的内容在外层这个文件中定义：

```go
package shard

// GroupName is the group name used in this package.
const GroupName = "shard.volcano.sh"
```







### 3. 自动生成Volcano API仓库中client相关代码

不需要做任何改动，直接运行：

```sh
./hack/update-codegen.sh
```



结果：pkg/apis/shard/v1alpha1目录下会自动生成一些深拷贝及其他go文件，client目录下会生成对应的client，informer，listener等go文件：

![image-20251119150531526](https://markdown-1301334775.cos.eu-frankfurt.myqcloud.com/image-20251119150531526.png)



### 4. Volcano 主仓改动

由于改动了api仓库，在Volcano主仓中要引用本地改动的api仓，所以需要在go mod中添加replace

```sh
# 将路径替换为你实际的 apis 仓库路径
go mod edit -replace volcano.sh/apis=../apis
```



由于需要自动生成yaml文件，需要

#### 1. 修改hack/generate-yaml.sh:

Step2（大约112行） 中添加

```sh
...
tail -n +2 ${VOLCANO_CRD_DIR}/bases/topology.volcano.sh_hypernodes.yaml > ${HELM_VOLCANO_CRD_DIR}/bases/topology.volcano.sh_hypernodes.yaml
tail -n +2 ${VOLCANO_CRD_DIR}/bases/shard.volcano.sh_nodeshards.yaml > ${HELM_VOLCANO_CRD_DIR}/bases/shard.volcano.sh_nodeshards.yaml  # <---添加这一行

# sync jobflow bases
tail -n +2 ${JOBFLOW_CRD_DIR}/bases/flow.volcano.sh_jobflows.yaml > ${HELM_JOBFLOW_CRD_DIR}/bases/flow.volcano.sh_jobflows.yaml
...
```

Step3（大约160行）添加

```sh
...     
      -s templates/scheduling_v1beta1_queue.yaml \
      -s templates/nodeinfo_v1alpha1_numatopologies.yaml \
      -s templates/topology_v1alpha1_hypernodes.yaml \
      -s templates/shard_v1alpha1_nodeshards.yaml \   # <---添加这一行
      -s templates/webhooks.yaml"
...
```



#### 2. 修改makefile

修改manifests方法（大约112行），第一个paths末尾添加apis仓库中定义的位置

```makefile
# Generate manifests e.g. CRD, RBAC etc.
manifests: controller-gen
	go mod vendor
	# volcano crd base
	$(CONTROLLER_GEN) $(CRD_OPTIONS) paths="./vendor/volcano.sh/apis/pkg/apis/scheduling/v1beta1;./vendor/volcano.sh/apis/pkg/apis/batch/v1alpha1;./vendor/volcano.sh/apis/pkg/apis/bus/v1alpha1;./vendor/volcano.sh/apis/pkg/apis/nodeinfo/v1alpha1;./vendor/volcano.sh/apis/pkg/apis/topology/v1alpha1;./vendor/volcano.sh/apis/pkg/apis/shard/v1alpha1" output:crd:artifacts:config=config/crd/volcano/bases
	# generate volcano job crd yaml without description to avoid yaml size limit when using `kubectl apply`
	$(CONTROLLER_GEN) $(CRD_OPTIONS_EXCLUDE_DESCRIPTION) paths="./vendor/volcano.sh/apis/pkg/apis/batch/v1alpha1" output:crd:artifacts:config=config/crd/volcano/bases
	# jobflow crd base
	$(CONTROLLER_GEN) $(CRD_OPTIONS) paths="./vendor/volcano.sh/apis/pkg/apis/flow/v1alpha1" output:crd:artifacts:config=config/crd/jobflow/bases
	# generate volcano jobflow crd yaml without description to avoid yaml size limit when using `kubectl apply`
	$(CONTROLLER_GEN) $(CRD_OPTIONS_EXCLUDE_DESCRIPTION) paths="./vendor/volcano.sh/apis/pkg/apis/flow/v1alpha1" output:crd:artifacts:config=config/crd/jobflow/bases
```





### 5. 自动生成CRD yaml

```sh
make generate-yaml
```



### 6. 自动拷贝对应的yaml

注意：这边必须要加上这个tag，否则会修改原来的镜像的tag为commit id

```sh
TAG=latest make update-development-yaml
```



### 7. 验证

CRD会自动被创建出来并拷到对应位置，参考：<img src="https://markdown-1301334775.cos.eu-frankfurt.myqcloud.com/image-20251119154228629.png" alt="image-20251119154228629" style="zoom:33%;" />



在自己的k8s集群上使用config/crd/volcano/bases/xxx.yaml来验证就ok了